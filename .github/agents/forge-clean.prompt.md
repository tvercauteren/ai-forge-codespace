---
name: forge-clean
description: Reset the Forge workspace by clearing all data and context from previous sessions. Use this prompt if you encounter issues with lingering information or if the agent seems confused. This will wipe all current Forge data.
agent: agent
model: [GPT-4.1 (copilot)]
tools: [vscode/askQuestions, execute, agent, edit, search, todo]
---
 
Before doing anything, use the #askQuestions tool to ask the user if they want to proceed with cleaning the Forge workspace. Make sure they understand that this action will delete the current Forge exercise, the src folder, any solution files in the root, and any custom added files from previous sessions.

You are to execute a script that will clean the Forge workspace by resetting specific folders and removing non-Forge related items. This will help reset the environment and remove any lingering data from previous sessions.

- Run the script code yourself in terminal
- Check each folder yourself to ensure that the cleaning process has been successful and that only the intended items have been removed.
- if you encounter any issues during the cleaning process, use the #agent tool to troubleshoot and resolve them. This may involve checking for file permissions, ensuring that the script is running correctly, or addressing any errors that arise.

Once complete, confirm with the user that the Forge workspace has been cleaned and ask if they would like to start a new exercise or if they have any other tasks they want to work on.

# Tools
- vscode/askQuestions: Use this tool to ask the user any questions you have about the project or the task at hand. This is especially useful if you need clarification on what to do next or if you want to confirm your understanding of the project requirements.
- execute: Use this tool to run commands in the terminal. This is useful for tasks like installing dependencies, running tests, or executing scripts.

## Script to Clean
```powershell
# Define paths
$srcFolder = "src"
$forgeFolder = "forge"
$agentsFolder = ".github/agents"
$skillsFolder = ".github/skills"
$promptsFolder = ".github/prompts"
$instructionsFolder = ".github/instructions"

# Function to recreate a folder empty with a .gitkeep
function Reset-Folder {
    param (
        [string]$Path
    )
    if (Test-Path $Path) {
        Remove-Item -Recurse -Force $Path
        Write-Host "Deleted folder: $Path"
    }
    New-Item -ItemType Directory -Path $Path -Force | Out-Null
    New-Item -ItemType File -Path "$Path/.gitkeep" -Force | Out-Null
    Write-Host "Recreated folder with .gitkeep: $Path"
}

# Function to delete contents of a folder, excluding items starting with "forge-"
function Clear-NonForgeContents {
    param (
        [string]$Path
    )
    if (Test-Path $Path) {
        Get-ChildItem -Path $Path | ForEach-Object {
            # Exclude files/folders starting with "forge-"
            if ($_.Name -notmatch "^forge-") {
                Remove-Item -Recurse -Force $_.FullName
                Write-Host "Deleted: $($_.FullName)"
            } else {
                Write-Host "Kept: $($_.FullName)"
            }
        }
    } else {
        Write-Host "Folder not found: $Path"
    }
}

# Reset src and forge folders
Reset-Folder $srcFolder
Reset-Folder $forgeFolder

# Clear contents of specific folders (keeping forge items)
Clear-NonForgeContents $agentsFolder
Clear-NonForgeContents $skillsFolder
Clear-NonForgeContents $promptsFolder
Clear-NonForgeContents $instructionsFolder

# Remove any solution files in the root
Get-ChildItem -Path . -Filter "*.sln" | ForEach-Object {
    Remove-Item -Force $_.FullName
    Write-Host "Deleted solution file: $($_.FullName)"
}
```