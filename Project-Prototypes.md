# Initial Project Prototype V0.1

So the idea initially came to us on Friday the 23rd of October 2026, so I immediately got to work trying to make an initial prototype to work as a proof of concept for the idea.

I first started off by doing some research on what coding language I should do this in. The two that I finalised it to where:
* Python 
> The pros of using this is that it is very simple to use and I have a bit of experience with it and it is very simple to use AI APIs
* HTML
> The pros of using HTML is that I have quite a bit of experience using HTML but a downside to this is that it will be a bit harder to implement an AI into it. 

After some consideration and deliberation with my teammates we decided to start coding this project in Python, but my next issue is what libraries I should use for this project. Our original ideas for the project is that we would have some database implemented into this and ideally it would be a very easy to implement app or website. We would also need a AI provider, so after some deliberation we decided on the three libraries we would have to use. These were:
* pandas
* google (we need this to get genai)
* PIL (a newer version of the older and now deprecated library Pillow to process images)

After getting all of this finalised with the team I started to get to work on the code, but before doing this I had to read up on some of the documentation for all of these libraries as well as getting an API key. After reading through all of the documentations I started on some of the code, initially first trying to get the image widget to work. My initial code for just getting the image widget to work and save an image somewhere was as follows:

```python
#Importing the correct libraries
import streamlit as st
from google import genai 
from PIL import Image 

#Getting the title bar set up 
st.set_page_config(page_title="Talos Animal Recogniser", page_icon="🐱")
st.title("Talos Animal Recogniser 🐱")

#Getting a proper picture widget to load
picture = st.camera_input("Take a photo of an animal for me to analyse")
```

This is the result I got after running the code, as you can see I correctly got the site to display the image widget and display an image.
<img width="739" height="571" alt="Screenshot 2026-10-24 at 12 06 24" src="https://github.com/user-attachments/assets/a8ab677d-fae5-47e4-8982-520ae3d87e13" />






