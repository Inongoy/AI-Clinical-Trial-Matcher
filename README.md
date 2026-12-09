# AI-Clinical-Trial-Matcher
Python, Sentence-Transformers, ChromaDB, Streamlit

Describe a patient and it finds real trials they qualify for 

1. pull every recruiting trial from the clinicaltrials.gov API including the eligibility rules
2. turn each trial into an embedding and store in a vector database like chroma so similar trilas live together closely
3. when someone types in a patients condition, embed it and pull the 20 closest trials
4. Have an agent read each trials eligibility rules  and decide for each rule meet it, fail it, or not enough information
5. rank the trials by how many rules they met and show the top matches witht the reason in a steamlit app
