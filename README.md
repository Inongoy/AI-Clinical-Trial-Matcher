# AI Clinical Trial Matcher

The idea: describe a patient in plain text and get back a ranked list of recruiting clinical trials they might qualify for, with the reasons.

This repo only has a README for now. There is no code yet, so nothing here can be run.

## Why I want to build it

Trial eligibility rules are long and hard to read, and I wanted a project that combines search over text with a model that reads rules. It is also a way for me to practice working with embeddings and a vector database.

## Planned approach

1. Pull every recruiting trial from the ClinicalTrials.gov API, including the eligibility criteria.
2. Turn each trial into an embedding and store it in a vector database (Chroma) so similar trials sit close together.
3. When someone types in a patient's condition, embed it and fetch the 20 closest trials.
4. Have an agent read each trial's eligibility rules and mark every rule as met, failed, or not enough information.
5. Rank the trials by how many rules were met and show the top matches with the reasons in a Streamlit app.

## Planned stack

Python, Sentence-Transformers, ChromaDB, Streamlit.

## Status

Planning. No code, setup steps or results yet.
