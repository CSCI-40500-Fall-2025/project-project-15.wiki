# ML Description
Our project’s learning component uses a third-party LLM API to generate READMEs for user repositories. It works by providing a prompt to the LLM, contextualized by the user’s commit message history. It enhances user experience by reducing redundant work associated with writing comprehensive READMEs – instead of having to rewrite commit messages into a README, users only need to worry about writing thoughtful commit messages. 

# Integration
We integrated the component into our existing program by calling the LLM’s API and writing the output to the user’s README. We further integrated this component into our application using Github Actions and Docker, automating the logic on every push and allowing users to run the API logic in a container using their own keys.

# Challenges
We faced challenges getting accurate output due to reliance solely on the commit messages. Although it is good practice, it places an undue burden on users to write good commit messages.

# Self-assessment
The output is sometimes inaccurate for users that do not write descriptive commit messages. Rewriting the readme each time is also slow and can cause backwards progress for ussers.

# Improvement Roadmap
Analysis of core source code components, or source code comments, to better write readme files. Also, the creation of pull requests using the GitHub API to allow users to edit and integrate the generated READMEs at their leisure.
