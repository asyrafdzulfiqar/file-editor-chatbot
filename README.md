# Welcome to my File Editor Agent project!
---
This project was initiated out of attempts to hone my skills in programming with file manipulation in Python as well as using OpenAI's Large Language Model to suggest contents for the files. As the chatbot suggests contents, it would also execute CRUD operations on the files it is editing using custom-made tools by me!

This project serves the LLM agent a safe sandboxed environment to manipulate files that are within this project folder only. The goal of this project is to allow the agent to read, write and delete files upon user's request. As it reads to understand the context of a file, it will suggest an edit in JSON format for the type of scripts it is reading, such as Python and IPYNB. Scripts and notebooks have their own formatting that the agent adheres to, as documented in the `tools.py` file. 

Currently, the only supported types of files that the agent could edit are scripting files (Python, HTML, JSON, etc) and IPYNB notebooks. The project would expand to support documents like Word Doc and PowerPoint in the future.

## Agent Flow

The agent is designed to utilize CRUD tools for file manipulations as requested by the user. It is first made to understand the contents of the file before suggesting any updates to the user in JSON format. 

As it suggests new content, it is not allowed to execute any file overwrites before the user had confirmed the agent to do so. This adds a first layer of security for the agent to preserve the original file content before editing anything.

## Challenges and Future Implementations

In this project, I have identified a few challenges that would be remedied, added or enhanced in the future:

1. Currently, the agent has **no idea if the edits are satisfactory** in the first suggestion attempt as it has no way to identify potential coding format issues from its suggestion. In testing, I would have to keep asking the agent to re-read the file to detect formatting issues and correct them. This uses a lot of token and wastes user's time because for every suggestion, it would need approval before update execution. In the future, an environment will be added to ascertain the agent's JSON formatting and will allow the agent to correct its JSON formatting should the final code structure is wrong on the first or subsequent tries until it sees that no formatting issues are found.
2. There is no way for auditors to ensure that human oversight was confirmed before coding suggestions were accepted. Without this, anybody is liable to blame the agent for updating scripts without human oversight. Thus, in the future, before every update, the user would have to pass in a password to approve changes. This password would have been tied to the user's name in the system, thus allowing accountability by those who approved agent's file updates or deletions. Such actions would be stored in a database holding records of anybody who manipulated anything in the main working directory using an agent.
3. As the agent has free will to suggest file contents based on user's request, the agent has no safeguards against requests to create files that would compromise system secrets such as environment variables, `.env` files, or anything of sensitive nature. In the future, a systematic check for file extensions and any contents with secrets extension shall be performed and deny such creations or suggestions by the agent.
