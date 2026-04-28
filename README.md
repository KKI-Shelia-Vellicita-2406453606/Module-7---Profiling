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

# Conclusion
Comparing the original and optimized JMeter logs shows a big improvement, especially for the /all-student endpoint. Before, this endpoint took about approximately 9,800 milliseconds (9.8 seconds) on average because of a serious N+1 query issue. After changing the repository to fetch all mappings with one database query, the response time dropped to around 960 milliseconds. This resulted in a 10x speedup and much less load on the database.
The other two endpoints also improved after the Java-level changes. The /all-student-name endpoint’s response time went from about 62ms to 27ms by replacing slow string concatenation with a Stream-based StringBuilder. For the /highest-gpa endpoint, using native stream operations reduced the average response time from 29ms to 25ms. In general, switching from heavy loops to better SQL queries and memory handling met the performance goals and made the application much faster.
