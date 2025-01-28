# Movie Recommentation Chatbot with RAG

wiki page of the [ChatBot Agentic RAG Repository](https://github.com/Jalagarto/movie_recommendation_simple_rag)

### Introduction:
I have developed the software it as a production-ready package. All dependencies are added to pyproject.toml. I have also dockerized it for portability. Unit tests & github actions CI pipeline have also been 
implemented. This will improve robustness and speed up future improvements to be deployed.

The code has been written as clean, modular, maintainable and well-documented as possible. Finally
best coding practices as type hint and code formatting following PEP standards have been kept in mind.

For instructions on how to run the code end2end (including tests) see the README.md

#### Basic Workflow

```mermaid
graph LR
    A[Streamlit] --> B{Router}
    B --> |Agent 1| C[Trending movies]
    B --> |Agent 2| D[Netflix]
```


### Objective:
Develop a Movie Recommendation Chatbot using Retrieval-Augmented Generation (RAG) to provide personalized recommendations for Trending Movies and Netflix Movies and Shows.

### Approach:

    Two specialized agents:
        Agent 1: Current Trending Movies, using GPT for finding the best match
        Agent 2: Netflix Movies and Shows, using NLP to filter netflix data before asking for a recommendation to GPT
    Query Routing: Simple routing to the appropriate agent based on query content.
    RAG: Combines a retriever and generator for accurate, context-aware responses.

### Technologies:

    Streamlit: Frontend interface.
    OpenAI GPT: For generating responses via RAG.
    Requests & APIs: For retrieving movie data.
    Poetry: For dependency management.
    Github Actions: For CI pipeline and integrated Unit Tests
    Docker: for portability

### Challenges:

    Query Classification: Ensured accurate routing through keyword-based matching and NLP.

### Conclusion:
The project demonstrates how RAG can improve chatbot performance, offering precise and dynamic movie recommendations.


### TODOes:
Due to the lack of time the scope has been limited to make the code production-ready, but
several improvements Should still be done in next iterations:
1. Fine-tune the routing mechanism for high accuracy in classifying queries.
2. Add fallback/error handling for cases where:
    1. External APIs are unavailable.
    2. Queries fall outside the agents' expertise.
    3. Evaluation of retrieval performance vs production performance (make code faster and more scalable)

### Evaluation Plan
Use both quantitative and qualitative approaches:

    1. Simulated Tests: Create a dataset of queries (e.g., "What’s trending now?", "What’s good on Netflix?") and evaluate accuracy, precision, and latency.
    2. User Testing: Get feedback from test users to assess conversational quality and UX.
    3. Stress Testing: Test the system under high query loads to measure robustness.
    4. Use metrics such as Precision@K, Mean Reciprocal Rank (MRR), and response latency to measure system effectiveness.
    5. Incorporate stress tests for scaling and performance under high query loads.


## Appendix I: Processes

<img src="https://github.com/user-attachments/assets/428672f9-f371-427d-babe-9488201da55a" alt="Description of the image" width="1000" />
<br><br>
<img src="https://github.com/user-attachments/assets/9e87fafd-6a0a-4250-9192-1c421c79832b" alt="Description of the image" width="1100" />
<br><br>
<img src="https://github.com/user-attachments/assets/62e255da-e0bd-4173-a831-7a5da5c6836d" alt="Description of the image" width="1100" />
<br><br>
<img src="https://github.com/user-attachments/assets/2d54daaa-54cd-430d-9de1-c3f5772c0754" alt="Description of the image" width="1200" />
<br><br>
<img src="https://github.com/user-attachments/assets/6793a628-b492-4174-8698-57f55c7e1773" alt="Description of the image" width="1200" />