# Screenshots
## JMeter Screenshots
test_plan_1
<img width="1171" height="765" alt="Screenshot 2026-04-28 at 13 50 25" src="https://github.com/user-attachments/assets/ed0f390d-9fff-4caf-a78c-4b1ff47a7f02" />
test_plan_2
<img width="1175" height="761" alt="Screenshot 2026-04-28 at 16 22 05" src="https://github.com/user-attachments/assets/2b831ccc-a576-4f4d-95e4-8c049190b58a" />
test_plan_3
<img width="1175" height="759" alt="Screenshot 2026-04-28 at 16 33 03" src="https://github.com/user-attachments/assets/e079e404-8fa6-4a20-8bcb-3091207464e9" />
## Terminal Screenshots
test_plan_1
<img width="702" height="279" alt="Screenshot 2026-04-28 at 16 37 09" src="https://github.com/user-attachments/assets/b3454667-3209-443f-be9a-cdfcba60d9e7" />
test_plan_2
<img width="692" height="320" alt="Screenshot 2026-04-28 at 16 37 48" src="https://github.com/user-attachments/assets/ca4dc783-2030-4335-9039-476f618ed7d0" />
test_plan_3
<img width="691" height="258" alt="Screenshot 2026-04-28 at 16 38 08" src="https://github.com/user-attachments/assets/4993ed6a-1ddf-43d3-9308-71cbb0bf215c" />
## 'testresults.jlt' Files Screenshots
test_plan_1
<img width="768" height="534" alt="Screenshot 2026-04-28 at 16 43 42" src="https://github.com/user-attachments/assets/2ddb8076-ee19-49df-ab86-d6f41e2909e2" />
test_plan_2
<img width="768" height="534" alt="Screenshot 2026-04-28 at 16 44 15" src="https://github.com/user-attachments/assets/b915cf33-7fa4-479a-98cc-33aa171ff430" />
test_plan_3
<img width="768" height="534" alt="Screenshot 2026-04-28 at 16 44 26" src="https://github.com/user-attachments/assets/749fae49-700c-4b20-a6ba-efaf63c76564" />

# Optimized Performance Screenshots
test_plan_1
<img width="1288" height="876" alt="Screenshot 2026-04-28 at 18 11 50" src="https://github.com/user-attachments/assets/14461805-24ec-4c91-a7cb-8c374c0e7f2b" />
<img width="768" height="534" alt="Screenshot 2026-04-28 at 18 02 29" src="https://github.com/user-attachments/assets/0f8bf1b1-c01e-4414-ac86-503041106c4c" />
test_plan_2
<img width="1288" height="876" alt="Screenshot 2026-04-28 at 18 12 03" src="https://github.com/user-attachments/assets/f4d797fc-20c7-446e-8b41-902571f1bc0e" />
<img width="768" height="534" alt="Screenshot 2026-04-28 at 18 02 42" src="https://github.com/user-attachments/assets/83b65766-7369-47f7-8498-7e01401c50bd" />
test_plan_3
<img width="1288" height="876" alt="Screenshot 2026-04-28 at 18 12 15" src="https://github.com/user-attachments/assets/4e1ba207-4289-42c1-8dde-621bc17cb20c" />
<img width="768" height="534" alt="Screenshot 2026-04-28 at 18 02 50" src="https://github.com/user-attachments/assets/f0743d19-db98-4f1d-989a-58aec9f39e82" />

### Conclusion
Comparing the original and optimized JMeter logs shows a big improvement, especially for the /all-student endpoint. Originally, this endpoint took an average of 26,046 milliseconds (over 26 seconds) to process requests due to the severe N+1 query bottleneck. After updating the repository to fetch all mappings in a single database query, the response time dropped to around 1,500 milliseconds (over 1.5 seconds). This resulted in achieving an approximately 17x speedup and vastly reducing the database load.
The other two endpoints also improved after the Java-level changes. The /all-student-name endpoint’s response time went from about 62ms to 27ms by replacing slow string concatenation with a Stream-based StringBuilder. For the /highest-gpa endpoint, using native stream operations reduced the average response time from 29ms to 25ms. In general, switching from heavy loops to better SQL queries and memory handling met the performance goals and made the application much faster.
<br> The optimizations improve both database I/O and Java memory management by removing unnecessary operations. For the /all-student endpoint, the serious "N+1 query" issue is fixed by replacing a loop that made thousands of database calls with a single bulk fetch. This change greatly reduced network traffic and database load. For the /all-student-name endpoint, the performance is improved by replacing inefficient string concatenation (+=), which creates and destroys many immutable string objects and causes heavy garbage collection, with Java Streams and 'Collectors.joining()'. This approach uses a memory-efficient StringBuilder behind the scenes. Lastly, for the /highest-gpa endpoint, we switched from manual 'for' loop iterations to Java Stream operations '.max()', which use optimized internal iteration to find the maximum value. These changes made the application much faster and more efficient.

# Reflection 
1. What is the difference between the approach of performance testing with JMeter and profiling with IntelliJ Profiler in the context of optimizing application performance?
Performance testing with JMeter evaluates the application externally by simulating actual user traffic, such as sending multiple concurrent HTTP requests to a specific endpoint. It measures systemic metrics including total response time, throughput (requests processed per second), and error rates to determine if the application's performance degrades, times out, or fails when accessed by many users simultaneously. In contrast, profiling with IntelliJ Profiler evaluates the application internally during execution. It attaches to the Java Virtual Machine (JVM) to track exactly how the code is processed by the server. It measures precise CPU execution time per method, memory allocation, and database query frequency, which allows developers to pinpoint the exact line of code or algorithm causing the performance delays identified by JMeter.

2. How does the profiling process help you in identifying and understanding the weak points in your application?
The profiling process replaces manual debugging and assumptions with concrete execution data. Instead of guessing why an application is responding slowly, the profiler records the exact sequence of method calls and measures the resources consumed by each. Visual tools like the Flame Graph display the entire call stack, where the width of a block instantly indicates which method is taking up the most processing time. Furthermore, the Method List provides exact CPU Time measurements for every function. These metrics explicitly proved that the primary weak point was the 'getAllStudentsWithCourses' method. The profiler revealed that the delay was not caused by a slow network connection, but by an architectural flaw known as the N+1 query problem, where the application was executing 10,000 redundant database queries sequentially inside a loop.

3. Do you think IntelliJ Profiler is effective in assisting you to analyze and identify bottlenecks in your application code?
Yes, IntelliJ Profiler is highly effective, particularly because modern Java applications built with frameworks like Spring Boot and Hibernate run thousands of hidden, automated background processes. Without a profiler, these background operations make it incredibly difficult to find the true source of a bottleneck. The profiler allows developers to filter the recorded data to isolate their specific application code. This direct visibility exposed inefficiencies that would otherwise remain hidden, such as the 'joinStudentNames' method. The profiler demonstrated that using a simple '+=' operator for string concatenation was triggering massive memory allocation and garbage collection overhead, allowing for a highly specific fix using 'StringBuilder'.

4. What are the main challenges you face when conducting performance testing and profiling, and how do you overcome these challenges?
The first major challenge is ensuring the accuracy of the baseline measurements due to the Java Just-In-Time (JIT) compiler. When a Java application first starts, the JVM interprets bytecode relatively slow. As the code runs repeatedly, the JIT compiler optimizes the most frequently used execution paths into highly efficient native machine code. If a profiler measurement or JMeter test is taken during the very first run, it will record artificially slow processing times that do not represent the application's true performance. This is reduced by performing warm up runs, sending multiple initial requests to the endpoints to trigger the JIT compilation before capturing the official profiling data. A second challenge is navigating the overwhelming volume of thread data generated by the server. This is resolved by utilizing the profiler’s search and filtering mechanisms to separate background server threads from the actual logic methods being analyzed.

5. What are the main benefits you gain from using IntelliJ Profiler for profiling your application code?
The primary benefit is the ability to perform targeted root-cause analysis rather than making blind code changes. The profiler categorizes the nature of the bottleneck, directing exactly what kind of optimization strategy is required. For example, it helps determine if an endpoint is I/O-bound which spends too much time waiting on database queries, as seen in the /all-student endpoint, Memory-bound which spends too much time allocating objects and running garbage collection, as seen with the Strings in /all-student-name, or CPU-bound that spends too much time doing sequential calculations, as seen in the manual for-loop of /highest-gpa. This precise categorization dictates whether the solution requires rewriting a SQL query, changing a data structure, or implementing a more efficient functional algorithm.

6. How do you handle situations where the results from profiling with IntelliJ Profiler are not entirely consistent with findings from performance testing using JMeter?
Inconsistencies between these tools arise because they measure different scopes of the application's lifecycle. JMeter measures the complete round trip time of an HTTP request. It includes the time it takes for the request to travel over the network, the time the server waits for a database connection, the execution of the database query itself, the internal Java processing time, and the time it takes to send the final JSON payload back to the client. However, the IntelliJ profiler strictly measures the internal CPU execution time of the JVM.
<br> If JMeter reports a 10-second delay, but the IntelliJ Profiler shows that the Java methods only took 100 milliseconds to execute, the results are inconsistent. To handle this, I immediately stop trying to optimize the Java code. Instead, I shift to external infrastructure components. This involves checking if the database connection pool is exhausted that can cause the application to wait in a queue for a connection, analyzing the database server to see if a table is missing an index, or checking for physical network latency and insufficient server hardware such as exhausted RAM or CPU limits.

7. What strategies do you implement in optimizing application code after analyzing results from performance testing and profiling? How do you ensure the changes you make do not affect the application's functionality?
My primary optimization strategies involve shifting the processing burden to the most efficient system and optimizing internal memory usage. If the profiler identifies excessive database queries (the N+1 problem), the strategy is to execute a single, bulk data fetch using optimized repository methods, drastically reducing network round trips. If the profiler identifies excessive memory allocation or CPU cycles spent on iterative loops, the strategy is to replace manual 'for' loops with native Java Stream API operations like '.max()' and mutable memory structures like 'StringBuilder' or 'Collectors.joining()', which utilize optimized internal iteration.  
<br> To ensure these optimizations do not break the application's functionality, the refactoring process must strictly follow to the principle of altering the internal processing logic without modifying the method signatures, such as the inputs and return types. Functionality is preserved and verified by ensuring that the final JSON output returned to the client application remains perfectly identical in structure, data types, and values compared to the output generated by the original unoptimized code.
