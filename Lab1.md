## Implementation
The implementation of Map-Reduce is in 3 main files in src/mr directory
 - coordinator.go : Implementation of coordinator
 - rpc.go : All required structured for RPC calls
 - worker.go : Implementation of worker 

## Overview
The below image has the complete flow of the application
![image](https://github.com/MinhThong14/MIT-6.5840-Distributed-System/assets/64180472/b8c3d680-2722-401a-afca-31ff3153da83)
[Image Source](https://github.com/nisarg1499/MIT-6.824-Labs/blob/main/docs_solutions/lab1-Distributed_Map_Reduce/system-overview.jpg)

## Details
 ### rpc.go
 The file contains all RPC definitions. There are 4 definitions were declared and used
   1. GetTaskArgs (empty): Arguments passed while requesting task from master
   2. GetTaskReply : From master to worker in reply to asking of task
   ```
   type  GetTaskReply  struct {
	TaskId 					int			-> task id from master to worker  
	FileName 				string		-> fetched from MapTask array and sent to worker
	TaskType 				string		-> map/reduce type
	AllTasksDone 			bool		-> used to check the termination of program
	NumberOfReducers 		int			-> used for creating the temp files for storing map (mr-X-Y) where Y is reduce task number
	TempMapFilesLocation 	[]string	-> used for reading files in reduce task
}
   ```

   3. ReportOnMapToMasterArgs : Arguments passed while reporting master on completion of map/reduce job by worker
   ```
type  ReportOnMapToMasterArgs  struct {
	Status					int			-> 0(not started)/1(running)/2(completed)
	TaskId 					int			-> update the status of particular taskId in master struct, also store temp file location in master struct based on task id (only for map)
	TempMapFilesLocation 	[]string	-> temp file locations generated during map tasks
}
   ```
   4. ReportOnMapToMasterReply (Empty) : From master to worker in reply of report of map/reduce job



