set [FUNCTIONS_WORKER_PROCESS_COUNT](https://docs.microsoft.com/en-us/azure/azure-functions/functions-app-settings#functions_worker_process_count) setting to the value of 10 in your Functions App Service if using any language other than C#.

This simply sets the maximum number of processes that our functions runtime can invoke within a single machine. This results in a non-blocking node.js functions if set to 10 (which is a maximum available value at a time of writing).

This information is based on [Azure Function behind the scenes](https://www.chroscielski.pl/you-should-know-this-before-using-azure-functions-with-node-js/)