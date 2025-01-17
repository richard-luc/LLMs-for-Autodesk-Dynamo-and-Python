# LLMs for Autodesk Dynamo and Python

<img src="https://raw.githubusercontent.com/DynamoDS/Dynamo/master/doc/distrib/Images/dynamo_logo_dark.png" width="260"/>  <img src="https://chunte-hfba.static.hf.space/images/Brand%20Logos/hf-logo-with-white-title.png" width="260"/>

## Overview

**LLMs for Autodesk Dynamo and Python** demonstrates how to connect large language models with Autodesk Dynamo workflows using CPython, GPT4All, and optional Hugging Face tooling.

The project focuses on Dynamo for Autodesk Revit and Civil 3D environments. It includes sample Dynamo graphs and Python scripts for local AI-assisted chat, code generation workflows, Revit data interaction, and experimental agent-style automation.

GPT4All can run models locally, which helps keep project data on the user's machine. Hugging Face support is also included for workflows that use hosted inference or locally configured Hugging Face models.

## Developer

- **Developer:** Richard
- **GitHub:** [https://github.com/richard-luc](https://github.com/richard-luc)

## Features

- GPT4All chat workflows inside Dynamo.
- WinForms-based chat interface with conversation history.
- Experimental code-agent workflow for reading Revit data and generating Dynamo/Revit Python code.
- Optional Hugging Face integration through `huggingface_hub`.
- Helper Dynamo graph for configuring CPython packages in Dynamo.
- Example system prompts for Revit and Dynamo Python assistance.

## Prerequisites

- Autodesk Revit 2023+ or Civil 3D with Dynamo.
- Dynamo 2+.
- Dynamo CPython 3 environment.
- GPT4All: [https://github.com/nomic-ai/gpt4all](https://github.com/nomic-ai/gpt4all).
- Hugging Face account and token, optional: [https://huggingface.co](https://huggingface.co).
- Smolagents, optional and experimental: [https://github.com/huggingface/smolagents](https://github.com/huggingface/smolagents).

## Installation

### 1. Start Dynamo

1. Launch Revit 2023+, Civil 3D, or Dynamo Sandbox.
2. Open a new Dynamo graph.
3. Add a CPython node once so Dynamo creates the embedded Python folders.

### 2. Configure Dynamo CPython

Autodesk Dynamo provides guidance for customizing the embedded Python installation:

[Customizing Dynamo's Python 3 installation](https://github.com/DynamoDS/Dynamo/wiki/Customizing-Dynamo's-Python-3-installation)

Typical setup steps:

1. Download `get-pip.py` from the official pip documentation: [https://pip.pypa.io/en/stable/installation/#get-pip-py](https://pip.pypa.io/en/stable/installation/#get-pip-py).
2. Place `get-pip.py` in the Dynamo CPython home folder, for example:

   ```text
   C:\Users\%USERNAME%\AppData\Local\python-3.9.12-embed-amd64\
   ```

3. Run `get-pip.py` from that Python environment to install pip.

### 3. Install Python Packages

Use the included Dynamo setup graph:

[PY - InstallCustomPythonModules.dyn](https://github.com/richard-luc/LLMs-with-Autodesk-Dynamo-Python/blob/main/GPT4all_DynamoScripts/PY%20-%20InstallCustomPythonModules.dyn)

Then install the required packages in Dynamo's CPython environment:

```powershell
pip install gpt4all
```

Optional packages:

```powershell
pip install huggingface_hub
pip install smolagents
```

### 4. Download or Configure Models

GPT4All will download supported local models when they are first loaded. Model files can be several gigabytes, so confirm available disk space before running the examples.

Example GPT4All usage:

```python
from gpt4all import GPT4All

model = GPT4All("Meta-Llama-3-8B-Instruct.Q4_0.gguf")

with model.chat_session():
    response = model.generate(
        "How can I run LLMs efficiently on my laptop?",
        max_tokens=1024,
    )
    print(response)
```

Optional Hugging Face setup:

```python
from huggingface_hub import InferenceClient, login

login("insert user token")

messages = [{"role": "user", "content": "What is the capital of France?"}]
client = InferenceClient("meta-llama/Meta-Llama-3-8B-Instruct")
response = client.chat_completion(messages, max_tokens=100)

print(response)
```

## Dynamo Sample Files

The `GPT4all_DynamoScripts` folder contains the main sample graphs and supporting Python files.

| Sample | Description |
| --- | --- |
| [PY - GPT4All_Chatbot_1_DynPlayer_.dyn](https://github.com/richard-luc/LLMs-with-Autodesk-Dynamo-Python/blob/main/GPT4all_DynamoScripts/PY%20-%20GPT4All_Chatbot_1_DynPlayer_.dyn) | Simple GPT4All chatbot for Dynamo Player. |
| [PY - GPT4All_Chatbot_2_UI_History.dyn](https://github.com/richard-luc/LLMs-with-Autodesk-Dynamo-Python/blob/main/GPT4all_DynamoScripts/PY%20-%20GPT4All_Chatbot_2_UI_History.dyn) | GPT4All chatbot with WinForms UI and conversation history. |
| [PY - GPT4All_Chatbot_3_UI_Agent.dyn](https://github.com/richard-luc/LLMs-with-Autodesk-Dynamo-Python/blob/main/GPT4all_DynamoScripts/PY%20-%20GPT4All_Chatbot_3_UI_Agent.dyn) | GPT4All code-agent workflow for reading and writing data. |
| [PY - HF_Chatbot_4_UI_Agent.dyn](https://github.com/richard-luc/LLMs-with-Autodesk-Dynamo-Python/blob/main/GPT4all_DynamoScripts/PY%20-%20HF_Chatbot_4_UI_Agent.dyn) | Hugging Face code-agent workflow for reading and writing data. |
| [DynamoPY-huggingface_ui.py](https://github.com/richard-luc/LLMs-with-Autodesk-Dynamo-Python/blob/main/GPT4all_DynamoScripts/DynamoPY-huggingface_ui.py) | Supporting Python UI script for the Hugging Face workflow. |

## Screenshots

### Simple Chatbot UI

![Simple Dynamo chatbot UI](Images/ChaBot_UI_Simple1.png)

### WinForms Chatbot UI

![WinForms Dynamo chatbot UI](Images/ChaBot_UI_Winforms_Complex1.png)

## Roadmap Ideas

- Local documentation retrieval and embeddings for project-specific assistance.
- Fine-tuned model workflows for Revit and Dynamo tasks.
- PyRevit integration for expanded Revit automation.
- Additional Dynamo script examples and reusable workflow templates.
- User feedback loops for improving prompt quality and generated code reliability.

## Contributing

Contributions are welcome. Please keep changes focused, documented, and easy to review.

Recommended contribution guidelines:

- Use clear, descriptive commit messages.
- Add comments where implementation details are not immediately obvious.
- Document new setup steps, dependencies, and sample files.
- Test Dynamo graphs in the intended Autodesk environment before submitting changes.

## License

This project is licensed under the Creative Commons Attribution-NonCommercial (CC BY-NC) license. Modification and redistribution are allowed for non-commercial use with attribution.

## Disclaimer

This project is experimental and may not be suitable for production environments. The code is provided as is, without warranty of any kind. Users are responsible for validating generated scripts, model outputs, and automation workflows before using them in live Autodesk projects.
