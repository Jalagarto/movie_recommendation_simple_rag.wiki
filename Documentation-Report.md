## Introduction:
Due to time constrains, the project has been developed as a prototype. 
Nevertheless I have built it as a product ready package, dockerized for portability,
Unit tests & github actions CI pipeline, which will improve robustness and speed up 
future iteration deployments.

The code has been writen as clean, maintainable and modular and well-documented as possible
and best practices have been kept in mind

For instructions on how to run the code end to end (including tests, see README.md)



## Next Steps:

1. Fine-tune the routing mechanism for high accuracy in classifying queries.
2. Add fallback/error handling for cases where:
    1. External APIs are unavailable.
    2. Queries fall outside the agents' expertise.

## Evaluation Plan

Use both quantitative and qualitative approaches:

    1. Simulated Tests: Create a dataset of queries (e.g., "What’s trending now?", "What’s good on Netflix?") and evaluate accuracy, precision, and latency.
    2. User Testing: Get feedback from test users to assess conversational quality and UX.
    3. Stress Testing: Test the system under high query loads to measure robustness.
    4. Use metrics such as Precision@K, Mean Reciprocal Rank (MRR), and response latency to measure system effectiveness.
    5. Incorporate stress tests for scaling and performance under high query loads.

