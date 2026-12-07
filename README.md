# IBM-Granite
# IBM Granite – EduTutorAI

## Project Overview

EduTutorAI is an AI-powered educational assistant built using IBM Granite 3.2 2B Instruct. It helps students understand educational concepts and practice their knowledge through automatically generated quizzes.

The application provides a simple interactive interface using Gradio.

## Features

### 1. Concept Explanation
- Explains educational concepts in detail.
- Provides examples to improve understanding.
- Generates explanations based on user input.

### 2. Quiz Generator
- Generates five quiz questions based on a given topic.
- Supports multiple-choice questions.
- Supports true/false questions.
- Supports short-answer questions.
- Provides answers in a separate section.

## Technologies Used

- Python
- IBM Granite 3.2 2B Instruct
- PyTorch
- Hugging Face Transformers
- Gradio

## Model Information

The application uses the `ibm-granite/granite-3.2-2b-instruct` model from Hugging Face.

## Installation

**Step 1: Clone the repository**

```bash
git clone https://github.com/Dasonika-S/IBM-Granite.git
cd IBM-Granite
```

**Step 2: Install the required libraries**

```bash
pip install gradio torch transformers
```

## How to Run

Run the Python application:

```bash
python "edututorai (1).py"
```

The application will launch a Gradio interface in your browser.

## How to Use

1. Open the EduTutorAI application.
2. Select the Concept Explanation tab to learn about a topic.
3. Enter a concept and click Explain.
4. Select the Quiz Generator tab to create practice questions.
5. Enter a topic and click Generate Quiz.
6. Review the generated questions and answers.

## Hardware Support

- CPU execution is supported.
- CUDA-enabled GPU execution is supported when available.
- The model is loaded automatically using the available hardware.

The model requires sufficient memory and an internet connection for its initial download.

## Important Note

AI-generated explanations and quiz answers may contain inaccuracies. Users should verify important educational information.

The application currently uses Gradio's public sharing option (`share=True`). Avoid entering private or sensitive information.

## Future Enhancements

- Add subject-wise learning options.
- Improve quiz customization.
- Add difficulty-level selection.
- Introduce student progress tracking.
- Improve the user interface.

## Acknowledgements

- IBM Granite
- Hugging Face
- Gradio
- PyTorch

## License

Please refer to the repository's license information before reusing or distributing this project.
