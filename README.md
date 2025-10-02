 My Semantic Book Recommender Project with LLMs

I've put together all the code for building a semantic book recommender using large language models (LLMs). I structured it around five main parts that I worked on:

1. Cleaning up the text data (you'll find the code in the notebook data-exploration.ipynb).
2. Implementing semantic (vector) search and setting up a vector database (check out the notebook vector-search.ipynb). This lets you search for books that match natural language queries, like "a story about someone out for revenge."
3. Using zero-shot classification with LLMs for text categorization (in the notebook text-classification.ipynb). I used this to tag books as "fiction" or "non-fiction," so you can filter recommendations easily.
4. Performing sentiment analysis with LLMs to pull out emotions from the text (code's in sentiment-analysis.ipynb). This helps sort books by their vibe – think how suspenseful, happy, or melancholic they are.
5. Building a simple web app with Gradio for interactive book recommendations (that's in the file gradio-dashboard.py).


I've included a requirements.txt file with everything listed, so you can just run pip install -r requirements.txt to set it up.

For the vector database part, make sure to create a .env file in the root folder with your OpenAI API key, like OPENAI_API_KEY=your-key-here. I explain the steps in the notebooks.

The dataset I used comes from Kaggle.
