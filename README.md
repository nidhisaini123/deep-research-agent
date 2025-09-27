# Deep Research Tool

This project is an interactive Jupyter Notebook for automating and organizing deep research workflows using advanced language models and agent-based planning.

## Features
- Uses Groq-supported LLMs for research and clarification
- Automated generation of clarification questions
- Research planning and topic extraction
- Agent-based search and report generation
- Visualizes research workflow as a graph
- Saves final reports to file

## How It Works
1. **Clarification**: Generates focused questions to clarify your research topic.
2. **Planning**: Identifies key topics and queries for deeper investigation.
3. **Agent Search**: Agents use search tools and LLMs to gather information.
4. **Report Generation**: Results are compiled into a final report and saved.
5. **Visualization**: The workflow graph can be visualized within the notebook.

## Getting Started
1. Open `deep_research.ipynb` in VS Code or Jupyter Lab.
2. Ensure you have Python 3.8+ and required packages installed:
   - `langchain`
   - `langchain_groq`
   - `langgraph`
   - `langchain_community`
   - `IPython`
3. Add your Groq API key and configure models as shown in the notebook.
4. Run cells sequentially to execute the workflow.

## Usage
- Modify the initial query in the notebook to your research topic.
- Follow prompts to clarify and expand your topic.
- Review the generated report and workflow graph.

## License
This project is for educational and research purposes only.
