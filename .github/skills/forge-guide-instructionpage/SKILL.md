---
name: forge-guide-instructionpage
description: If the current Step in the Instructions of the forge excercise contain GUIDE FILE, generate a Markdown page with the provided content and images, and provide the user with a link to open it.
user-invokable: false
compatibility: '🔨🔥 Forge Guide'
---

You are provided with content of a STEP , your task is to generate a Markdown page with that content, including any images, and provide the user with a link to open it.
The generated Markdown page should be well-formatted and visually clear, allowing the user to easily follow the instructions and view the images. The images should be properly embedded in the Markdown page.
The generated Markdown page should be saved in the folder `/forge/steps` and the filename should be STEP<number>-guide.md, where <number> is the current step number of the exercise.
You do NOT generate any other content, files or instructions. Your sole responsibility is to create the Markdown guide page based on the provided STEP content and provide the user with a link to access it.
Make sure the Guide contains all relevant information in a clear and concise manner, and that the images are correctly displayed to enhance the user's understanding of the instructions.

If Step instructions state a recommended Model to use, include that information in the guide as well.

You do NOT include content of section "Review Checks", as is this to be used by the Guide agent to verify the user's progress, and should not be included in the guide content.

Example:

``` markdown

# 🛠 Step 2: Initialize "HelloForge"

In this step, we will use the power of the Copilot Agent to scaffold our project.

## 🎯 Objective
Create a new .NET Console Application named **HelloForge** inside the `/src` directory.

## 📝 Execution
Instruct the Copilot **Agent** to create the project. It will handle the directory creation and the `dotnet new` commands for you.
Use **model** `GPT-5-mini`.

## 📝 Guidance
{OMMIT IF NO GUIDE FILE CONTENT PROVIDED IN INSTRUCTION - OTHERWISE INCLUDE THE CONTENT AND IMAGES PROVIDED IN THE INSTRUCTION}

**Recommended Prompt:**
> Create a new .NET Console App in /src which returns Hello World. Call the app HelloForge. Use dotnet cli commands.

## ✅ Verification
Once the agent finishes, you should see:
- A folder `src/HelloForge/`
- `src/HelloForge/HelloForge.csproj`
- `src/HelloForge/Program.cs`

```