Welcome to the LThreadPool wiki!
#Usage
##Sample 1
        `auto pool = LThreadPool::getInstance();`
	`pool->pushTask([=]() {`
		`LLOG("i'm a sub thread task 1");`
		`int count = 0;`
		`do {`
			`LLOG("i'm task 1");`
			`count = count + 1;`
		`} while (count < 10);`
	`});`
	`pool->pushTask([=]() {`
		`LLOG("i'm a sub thread task 2");`
		`int count = 0;`
		`do {`
			`LLOG("i'm task 2");`
			`count = count + 1;`
		`} while (count < 8);`
	`});`
	`pool->pushTask([=]() {`
		`LLOG("i'm a sub thread task 3");`
		`int count = 0;`
		`do {`
			`LLOG("i'm task 3");`
			`count = count + 1;`
		`} while (count < 12);`
	`});`

#Tips:
1. Get the thread-pool instance. there will be 1 default sub thread created.
2. If you want more sub-thread to do your task, you can use 'addThread(count)' to create a new sub-thread.
3. Every sub-thread will do scanning the task-queue all the time when it's idle.

single-thread&multi-task / multi-thread&multi-task supported.

See the test code for more information please.