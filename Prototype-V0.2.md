# Initial Project Prototype V0.2

So after getting the initial success of getting the image widget to correctly load and display an image, we decided as a team that our next course of action would be to integrate the AI into the project. Seeing as this was the first time I would attempt to integrate an AI into one of my projects I decided that I would break it down into 5 steps. The steps I broke the process down into were as follows:

1. Get an API Key for the project 
2. Add the API Key into the terminal window being used to host this project
3. Initialise the API in my code 
4. Integrate the AI into the code using the API
5. Do testing

### Step 1:

My first step was first acquiring an API Key I could use. After doing some quick research on how to obtain an API Key I decided to first head to the [Google AI Studio](https://aistudio.google.com/welcome) website, I then proceeded to sign in and just take a look around the UI.

I then got started with getting an API Key, it was a relatively simple process that was pretty self explanatory and guided by a setup wizard I was done in no time .

### Step 2:

The next milestone I wanted to hit was to embed the API Key into my terminal window that I would use for the local host control of this project. I knew that it would be a bad idea to hard code it into the python code as this would mean anyone could use it and incur charges so instead what I done was to embed it using an environment variable which would mean it was only visible on the backend and therefore only visible to me. There were a couple of steps involved in this process. The first of which was to open a terminal window and navigate to the folder in which my project is kept.

```bash 
cd /Users/yourname/Desktop/Robotics/Innovation\ Idea\  
```
Once you have successfully navigated to your folder in the terminal you can paste in the command 

```bash 
export GEMINI_API_KEY="YOUR_API_KEY"
```

That's it for this step meaning we have hit our 2nd milestone 



