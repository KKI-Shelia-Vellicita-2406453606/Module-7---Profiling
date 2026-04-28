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
