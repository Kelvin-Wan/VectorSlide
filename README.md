Automated Google Slides Generator
This project automates the creation of professional Google Slides presentations using an n8n workflow powered by Google's Gemini large language model. It allows you to generate a complete presentation from a simple form, including AI-generated content and images for each slide.

🌟 Features
AI-Powered Content Generation: Uses the Gemini API to generate professional slide titles, body text, and image prompts based on your key content points.

Dynamic Slide Creation: Automatically creates a Google Slides presentation and adds a specified number of slides to it.

Integrated Image Generation: Generates unique, relevant images for each slide using a descriptive prompt created by the AI.

Simple Form Trigger: Starts the entire process from a simple web form, making the workflow easy to use for anyone.

<img width="1614" height="376" alt="image" src="https://github.com/user-attachments/assets/f28720ce-a414-4392-bf12-a6dec1997591" />

⚙️ How It Works
The entire process is orchestrated by a single n8n workflow.

Form Trigger: A Form Trigger node initiates the workflow, capturing your input for the presentation's title, the number of slides, and the key content.

AI Content Generation: A Gemini node receives the user's input and acts as a professional presentation content creator. It is configured to generate a structured JSON array, where each object represents a single slide with a slideTitle, slideBody, and imagePrompt.

Presentation Creation: A Google Slides node creates a new, empty presentation using the title from the form.

Slide Loop: A Split in Batches node processes each slide object from the Gemini output individually.

Image Generation: A Gemini Generate Image node uses the imagePrompt from the current slide object to create a unique image, which is returned as a URL.

Slide Population: An HTTP Request node (or a custom Google Slides node) makes a batch update API call to Google Slides. This node uses the content from the AI and the image URL to add the new slide, title, body, and image to the presentation. The API request is structured as follows, similar to the selected code in this project:


Finalization: The workflow can be configured to move the final presentation to a specific Google Drive folder for easy access.

🛠️ Prerequisites
n8n: A running instance of n8n (self-hosted or cloud).

Google Gemini API Key: An API key with access to the Gemini model.

Google Account: A Google account with access to Google Slides and Google Drive.


