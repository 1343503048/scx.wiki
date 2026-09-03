```
// SPDX-License-Identifier: GPL-2.0
/*
 * Test: CFS bandwidth throttle limbo list fairness
 *
 * Verifies whether LIFO ordering of throttled_limbo_list causes measurable
 * fairness issues. When tasks are migrated into a throttled cgroup, they
 * are added to the limbo list via list_add() (head = LIFO). On unthrottle,
 * tg_unthrottle_up() iterates from head, so the last-migrated task is
 * re-enqueued first.
 *
 * Test procedure:
 * 1. Create a cgroup with tight CFS bandwidth (100us / 100ms)
 * 2. Fork N children in root cgroup; children sleep on pause()
 * 3. Start a burner in the test cgroup to exhaust quota → throttle
 * 4. Keep burner alive; migrate sleeping children one-by-one into
 *    the throttled cgroup → enqueue_throttled_task() → list_add()
 *    to limbo list (LIFO: last migrated at head)
 * 5. Send SIGUSR1 to wake all children simultaneously
 * 6. Collect wake-up timestamps; check if migration order correlates
 *    with wake-up order (LIFO = last migrated wakes first)
 *
 * Usage: ./test_throttle_limbo_fairness [nr_workers] [cpu]
 *
 * Requires: root, cgroup v1 with cpu controller
 */

#define _GNU_SOURCE
#include <errno.h>
#include <linux/limits.h>
#include <signal.h>
#include <sched.h>
#include <stdarg.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/mount.h>
#include <sys/stat.h>
#include <sys/wait.h>
#include <time.h>
#include <unistd.h>

#define CGROUP_ROOT	"/sys/fs/cgroup/cpu"
#define TEST_CG_NAME	"test_throttle_limbo"
#define DEFAULT_NR_WORKERS 8
#define QUOTA_US	100		/* 100us quota per 100ms period */
#define PERIOD_US	100000		/* 100ms period */
#define NR_ROUNDS	5		/* repeat test multiple rounds */

static volatile sig_atomic_t got_sigusr1;

struct result {
	int	id;
	int	migration_order;
	long	wake_ns;
};

static void sigusr1_handler(int sig)
{
	(void)sig;
	got_sigusr1 = 1;
}

static long ts_to_ns(const struct timespec *ts)
{
	return ts->tv_sec * 1000000000L + ts->tv_nsec;
}

static int cg_write(const char *path, const char *fmt, ...)
{
	char buf[PATH_MAX];
	va_list ap;
	FILE *f;

	va_start(ap, fmt);
	vsnprintf(buf, sizeof(buf), fmt, ap);
	va_end(ap);

	f = fopen(path, "w");
	if (!f)
		return -1;
	fputs(buf, f);
	fclose(f);
	return 0;
}

static void pin_cpu(int cpu)
{
	cpu_set_t set;

	CPU_ZERO(&set);
	CPU_SET(cpu, &set);
	sched_setaffinity(0, sizeof(set), &set);
}

/*
 * Child task: sleep until SIGUSR1, record timestamp when CPU is obtained.
 */
static void __attribute__((noreturn))
child_task(int id, int cpu, int ready_fd)
{
	struct timespec ts;
	char path[PATH_MAX];
	FILE *f;

	signal(SIGUSR1, sigusr1_handler);
	pin_cpu(cpu);

	/* Tell parent we're ready (sleeping in pause) */
	(void)write(ready_fd, &id, sizeof(id));

	while (!got_sigusr1)
		pause();

	/* Got SIGUSR1 - record when we actually got CPU */
	clock_gettime(CLOCK_MONOTONIC, &ts);

	snprintf(path, sizeof(path), "/tmp/throttle_limbo_r_%d", id);
	f = fopen(path, "w");
	if (f) {
		fprintf(f, "%d %ld\n", id, ts_to_ns(&ts));
		fclose(f);
	}
	_exit(0);
}

/*
 * Burner: spin to exhaust cgroup bandwidth quota.
 */
static void __attribute__((noreturn)) burner_task(void)
{
	while (1)
		;
}

static int setup_cgroup(char *cg_path, size_t len)
{
	char buf[PATH_MAX + 64];

	snprintf(cg_path, len, "%s/%s", CGROUP_ROOT, TEST_CG_NAME);
	mkdir(cg_path, 0755);

	snprintf(buf, sizeof(buf), "%s/cpu.cfs_period_us", cg_path);
	if (cg_write(buf, "%d", PERIOD_US)) {
		perror("write cpu.cfs_period_us");
		return -1;
	}

	snprintf(buf, sizeof(buf), "%s/cpu.cfs_quota_us", cg_path);
	if (cg_write(buf, "%d", QUOTA_US)) {
		perror("write cpu.cfs_quota_us");
		return -1;
	}
	return 0;
}

static void migrate_task(const char *cg_path, pid_t pid)
{
	char buf[PATH_MAX + 64];

	snprintf(buf, sizeof(buf), "%s/tasks", cg_path);
	cg_write(buf, "%d", pid);
}

static void cleanup_cgroup(const char *cg_path)
{
	char buf[PATH_MAX + 64];
	FILE *f;
	pid_t pid;

	snprintf(buf, sizeof(buf), "%s/tasks", cg_path);
	f = fopen(buf, "r");
	if (f) {
		while (fscanf(f, "%d", &pid) == 1)
			kill(pid, SIGKILL);
		fclose(f);
	}
	usleep(50000);

	snprintf(buf, sizeof(buf), "%s/cpu.cfs_quota_us", cg_path);
	cg_write(buf, "-1");
	rmdir(cg_path);
}

static void rm_result_files(int nr)
{
	char path[PATH_MAX];
	int i;

	for (i = 0; i < nr; i++) {
		snprintf(path, sizeof(path), "/tmp/throttle_limbo_r_%d", i);
		unlink(path);
	}
}

static int run_one_round(int nr_workers, int cpu, const char *cg_path,
			 struct result *results, long *wake_ns_out)
{
	pid_t *children, burner;
	int *ready_pipes;
	int i, ret = 0;
	struct timespec t_wake;

	children = calloc(nr_workers, sizeof(pid_t));
	ready_pipes = calloc(nr_workers * 2, sizeof(int));

	/* Fork children in root cgroup */
	for (i = 0; i < nr_workers; i++) {
		if (pipe(&ready_pipes[i * 2]) < 0) {
			ret = -1;
			goto free_out;
		}
		children[i] = fork();
		if (children[i] < 0) {
			ret = -1;
			goto free_out;
		}
		if (children[i] == 0) {
			close(ready_pipes[i * 2]);
			child_task(i, cpu, ready_pipes[i * 2 + 1]);
		}
		close(ready_pipes[i * 2 + 1]);
	}

	/* Wait for all children sleeping */
	for (i = 0; i < nr_workers; i++) {
		int id;
		(void)read(ready_pipes[i * 2], &id, sizeof(id));
		close(ready_pipes[i * 2]);
	}

	/* Start burner to exhaust quota */
	burner = fork();
	if (burner == 0) {
		pin_cpu(cpu);
		burner_task();
	}
	migrate_task(cg_path, burner);

	/* Wait for throttle: check nr_periods > 0 */
	for (i = 0; i < 5000; i++) {
		char stat_path[PATH_MAX];
		long nr_throttled = 0;
		FILE *f;

		snprintf(stat_path, sizeof(stat_path), "%s/cpu.stat", cg_path);
		f = fopen(stat_path, "r");
		if (f) {
			char line[256];
			while (fgets(line, sizeof(line), f)) {
				if (sscanf(line, "nr_throttled %ld", &nr_throttled) == 1)
					break;
			}
			fclose(f);
		}
		if (nr_throttled > 0)
			break;
		usleep(1000);
	}

	if (i >= 5000) {
		fprintf(stderr, "  WARNING: cgroup not throttled after 5s\n");
		kill(burner, SIGKILL);
		waitpid(burner, NULL, 0);
		ret = -1;
		goto kill_children;
	}

	/*
	 * Migrate sleeping children into throttled cgroup.
	 * Burner stays alive to keep consuming replenished runtime,
	 * ensuring the cgroup remains throttled during migration.
	 */
	for (i = 0; i < nr_workers; i++) {
		migrate_task(cg_path, children[i]);
		usleep(2000);	/* 2ms gap for clear ordering */
	}

	/* Wake all children at once */
	usleep(5000);
	for (i = 0; i < nr_workers; i++)
		kill(children[i], SIGUSR1);
	clock_gettime(CLOCK_MONOTONIC, &t_wake);
	*wake_ns_out = ts_to_ns(&t_wake);

	/* Collect results */
	for (i = 0; i < nr_workers; i++) {
		int status;
		waitpid(children[i], &status, 0);
	}

	/* Kill burner */
	kill(burner, SIGKILL);
	waitpid(burner, NULL, 0);

	/* Read result files */
	for (i = 0; i < nr_workers; i++) {
		char path[PATH_MAX];
		FILE *f;

		snprintf(path, sizeof(path), "/tmp/throttle_limbo_r_%d", i);
		f = fopen(path, "r");
		if (!f) {
			results[i].wake_ns = 0;
			results[i].id = i;
			results[i].migration_order = i;
			continue;
		}
		(void)fscanf(f, "%d %ld", &results[i].id, &results[i].wake_ns);
		fclose(f);
		results[i].migration_order = i;
	}

	rm_result_files(nr_workers);

free_out:
	free(children);
	free(ready_pipes);
	return ret;

kill_children:
	for (i = 0; i < nr_workers; i++) {
		kill(children[i], SIGKILL);
		waitpid(children[i], NULL, 0);
	}
	rm_result_files(nr_workers);
	free(children);
	free(ready_pipes);
	return ret;
}

static void print_round(int round, int nr_workers, struct result *results,
			long wake_ns)
{
	int *order;
	int i, j;

	order = calloc(nr_workers, sizeof(int));
	for (i = 0; i < nr_workers; i++)
		order[i] = i;

	/* Sort by wake_ns (insertion sort) */
	for (j = 1; j < nr_workers; j++) {
		int key = order[j];
		int k = j - 1;
		while (k >= 0 &&
		       results[order[k]].wake_ns > results[key].wake_ns) {
			order[k + 1] = order[k];
			k--;
		}
		order[k + 1] = key;
	}

	printf("\n--- Round %d ---\n", round + 1);
	printf("%-6s %-10s %-10s %-14s\n",
	       "Rank", "ID", "Mig-Ord", "Delta(us)");

	for (i = 0; i < nr_workers; i++) {
		int idx = order[i];
		long delta_us = (results[idx].wake_ns - wake_ns) / 1000;

		printf("%-6d %-10d %-10d %-14ld\n",
		       i + 1, results[idx].id,
		       results[idx].migration_order, delta_us);
	}

	/* Compute Kendall tau between migration_order and wake_rank */
	int concordant = 0, discordant = 0;
	for (i = 0; i < nr_workers; i++) {
		for (j = i + 1; j < nr_workers; j++) {
			int mi = results[i].migration_order;
			int mj = results[j].migration_order;
			int wi = -1, wj = -1;
			for (int k = 0; k < nr_workers; k++) {
				if (order[k] == i) wi = k;
				if (order[k] == j) wj = k;
			}
			if ((mi < mj && wi < wj) || (mi > mj && wi > wj))
				concordant++;
			else
				discordant++;
		}
	}

	double tau = 0;
	int total = concordant + discordant;
	if (total > 0)
		tau = (double)(concordant - discordant) / total;

	/*
	 * tau ≈ -1: perfect LIFO (last migrated = first to wake)
	 * tau ≈  0: no correlation
	 * tau ≈ +1: perfect FIFO (first migrated = first to wake)
	 */
	printf("Kendall tau: %+.3f  ", tau);
	if (tau < -0.3)
		printf(">> LIFO pattern: later-migrated tasks wake earlier\n");
	else if (tau > 0.3)
		printf(">> FIFO pattern: earlier-migrated tasks wake earlier\n");
	else
		printf(">> No clear ordering pattern\n");

	free(order);
}

int main(int argc, char *argv[])
{
	int nr_workers = DEFAULT_NR_WORKERS;
	int cpu = 0;
	char cg_path[PATH_MAX];
	int round, ret = 0;
	struct result *results;

	if (argc > 1)
		nr_workers = atoi(argv[1]);
	if (argc > 2)
		cpu = atoi(argv[2]);
	if (nr_workers < 2 || nr_workers > 64) {
		fprintf(stderr, "Usage: %s [nr_workers (2-64)] [cpu]\n", argv[0]);
		return 1;
	}

	printf("=== CFS Throttle Limbo List Fairness Test ===\n");
	printf("Workers: %d, CPU: %d, Rounds: %d\n", nr_workers, cpu, NR_ROUNDS);
	printf("Quota: %dus / %dus period\n", QUOTA_US, PERIOD_US);
	printf("Expected: LIFO limbo list → last-migrated wakes first (tau ≈ -1)\n");

	if (setup_cgroup(cg_path, sizeof(cg_path))) {
		fprintf(stderr, "Failed to setup cgroup. Need root? cgroup v1 cpu controller?\n");
		return 1;
	}

	results = calloc(nr_workers, sizeof(struct result));

	for (round = 0; round < NR_ROUNDS; round++) {
		long wake_ns = 0;
		int r;

		rm_result_files(nr_workers);

		r = run_one_round(nr_workers, cpu, cg_path, results, &wake_ns);
		if (r < 0) {
			fprintf(stderr, "Round %d failed, skipping\n", round + 1);
			continue;
		}

		print_round(round, nr_workers, results, wake_ns);
	}

	printf("\n=== Summary ===\n");
	printf("If Kendall tau is consistently negative across rounds,\n");
	printf("LIFO ordering of throttled_limbo_list causes measurable unfairness.\n");
	printf("Fix: change list_add() to list_add_tail() in enqueue_throttled_task()\n");
	printf("     and throttle_cfs_rq_work().\n");

	free(results);
	cleanup_cgroup(cg_path);
	return ret;
}

```