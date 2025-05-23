# Current Tasks

- [X] Run the code with current model on the CNN/Dailymail dataset

 
# Discussion

- Had to change compute_senID() function in pre-run.py due to abstractive summary sentences in dataset
- Skipped the samples in compute_score.py that had less than k elements or NULL

# Questions

- Should I use all reference sentences combined or just 1 [Ans: the first 1 is fine]
- Dataset had 1600 samples and was taking some time to compute. Used 200 samples for now. Should I get access to GPU Server? [Ans: Yes will need it]


# New Tasks

- Apply access to GPU Server
- Maintain Github repository with proper documentation
- Now use further LLMs in the models: 


![Image20250522164410](https://github.com/user-attachments/assets/b561e398-9a0c-4ed2-8e2f-6cd56ff5bd8b)

	