# DSC/SUDS Workshop Materials

This repository contains comprehensive educational materials for the Data Science Club (DSC) and Statistics Undergraduate Data Science (SUDS) workshop series covering Fall 2025 and Spring 2026.

## Overview

These materials were created based on the syllabus provided and include both interactive presentations and hands-on Jupyter notebooks for each workshop topic. Each workshop is designed to provide students with both theoretical understanding and practical skills.

## Workshop Schedule

### Fall 2025

| Date | Organization | Topic | Presenter(s) | Materials |
|------|-------------|-------|-------------|-----------|
| 09/05/25 | DSC | Developer Basics + Git | Neil P | [Presentation](presentations/fall_2025/developer_basics_git/) • [Notebook](notebooks/fall_2025/developer_basics_git.ipynb) |
| 09/19/25 | SUDS | Dataframes/datatables | Jackson | [Presentation](presentations/fall_2025/dataframes_datatables/) • [Notebook](notebooks/fall_2025/dataframes_datatables.ipynb) |
| 10/03/25 | DSC | Data Viz | Yufei | [Presentation](presentations/fall_2025/data_viz/) • [Notebook](notebooks/fall_2025/data_viz.ipynb) |
| 10/17/25 | SUDS | Regressions | Ziyue | [Presentation](presentations/fall_2025/regressions/) • [Notebook](notebooks/fall_2025/regressions.ipynb) |
| 10/31/25 | DSC | NLP | Preetham + Yufei | [Presentation](presentations/fall_2025/nlp/) • [Notebook](notebooks/fall_2025/nlp.ipynb) |
| 11/14/25 | SUDS+DSC | Basic ML | Jackson + Andrew | [Presentation](presentations/fall_2025/basic_ml/) • [Notebook](notebooks/fall_2025/basic_ml.ipynb) |

### Spring 2026

| Date | Organization | Topic | Presenter(s) | Materials |
|------|-------------|-------|-------------|-----------|
| 01/23/26 | DSC | Agent Frameworks | Preetham | [Presentation](presentations/spring_2026/agent_frameworks/) • [Notebook](notebooks/spring_2026/agent_frameworks.ipynb) |
| 02/06/26 | DSC | SQL | Tor | [Presentation](presentations/spring_2026/sql/) • [Notebook](notebooks/spring_2026/sql.ipynb) |
| 02/20/26 | DSC | Deep Learning (including PyTorch) | Andrew | [Presentation](presentations/spring_2026/deep_learning/) • [Notebook](notebooks/spring_2026/deep_learning.ipynb) |
| 03/13/26 | SUDS+DSC | Reinforcement Learning | Andrew + Emily | [Presentation](presentations/spring_2026/reinforcement_learning/) • [Notebook](notebooks/spring_2026/reinforcement_learning.ipynb) |
| 03/27/26 | DSC | Cloud + Big Data | Neil P | [Presentation](presentations/spring_2026/cloud_big_data/) • [Notebook](notebooks/spring_2026/cloud_big_data.ipynb) |
| 04/17/26 | SUDS | Data Storytelling | Joanna | [Presentation](presentations/spring_2026/data_storytelling/) • [Notebook](notebooks/spring_2026/data_storytelling.ipynb) |

## Repository Structure

```
workshop_materials/
├── README.md                           # This file
├── presentations/                      # Interactive HTML presentations
│   ├── fall_2025/
│   │   ├── developer_basics_git/
│   │   ├── dataframes_datatables/
│   │   ├── data_viz/
│   │   ├── regressions/
│   │   ├── nlp/
│   │   └── basic_ml/
│   └── spring_2026/
│       ├── agent_frameworks/
│       ├── sql/
│       ├── deep_learning/
│       ├── reinforcement_learning/
│       ├── cloud_big_data/
│       └── data_storytelling/
├── notebooks/                          # Jupyter notebooks with exercises
│   ├── fall_2025/
│   │   ├── developer_basics_git.ipynb
│   │   ├── dataframes_datatables.ipynb
│   │   ├── data_viz.ipynb
│   │   ├── regressions.ipynb
│   │   ├── nlp.ipynb
│   │   └── basic_ml.ipynb
│   └── spring_2026/
│       ├── agent_frameworks.ipynb
│       ├── sql.ipynb
│       ├── deep_learning.ipynb
│       ├── reinforcement_learning.ipynb
│       ├── cloud_big_data.ipynb
│       └── data_storytelling.ipynb
└── workshop_research.md                # Research notes and references
```

## How to Use These Materials

### For Presenters

1. **Presentations**: Each workshop has an interactive HTML presentation that can be opened in any web browser. The presentations include:
   - Clear learning objectives
   - Comprehensive topic coverage
   - Interactive visualizations and examples
   - Practical exercises and activities
   - Additional resources for further learning

2. **Preparation**: Review both the presentation and corresponding Jupyter notebook before the workshop to understand the flow and prepare for questions.

### For Students

1. **Before the Workshop**: 
   - Review the presentation slides to get familiar with the topics
   - Ensure you have the required software installed (see Prerequisites below)

2. **During the Workshop**:
   - Follow along with the presentation
   - Participate in interactive exercises
   - Take notes on key concepts

3. **After the Workshop**:
   - Work through the Jupyter notebook exercises
   - Complete any unfinished activities
   - Explore the additional resources provided

### Prerequisites

To run the Jupyter notebooks, you'll need:

#### Python Environment
- Python 3.8 or higher
- Jupyter Notebook or JupyterLab

#### Required Libraries
Install the following packages using pip:

```bash
# Core data science libraries
pip install pandas numpy matplotlib seaborn plotly

# Machine learning libraries
pip install scikit-learn tensorflow torch torchvision

# NLP libraries
pip install nltk spacy transformers

# Database and cloud libraries
pip install sqlalchemy psycopg2-binary boto3

# Additional utilities
pip install requests beautifulsoup4 jupyter ipywidgets
```

#### For Specific Workshops

**Developer Basics + Git**:
- Git installed on your system
- Code editor (VS Code, PyCharm, etc.)

**SQL Workshop**:
- SQLite (included with Python)
- Optional: PostgreSQL for advanced exercises

**Deep Learning Workshop**:
- GPU support recommended but not required
- CUDA toolkit (for GPU acceleration)

**Agent Frameworks Workshop**:
- OpenAI API key (for some examples)
- LangChain library: `pip install langchain`

**Cloud + Big Data Workshop**:
- AWS/Azure/GCP account (free tier sufficient)
- Apache Spark: `pip install pyspark`

## Workshop Descriptions

### Fall 2025 Workshops

#### 1. Developer Basics + Git (09/05/25)
**Presenter**: Neil P (DSC)
**Topics**: Programming fundamentals, version control, collaborative development
**Skills**: Python basics, Git workflow, GitHub, best practices

#### 2. Dataframes/Datatables (09/19/25)
**Presenter**: Jackson (SUDS)
**Topics**: Data manipulation, pandas fundamentals, data cleaning
**Skills**: DataFrame operations, data loading, exploratory data analysis

#### 3. Data Visualization (10/03/25)
**Presenter**: Yufei (DSC)
**Topics**: Visualization principles, matplotlib, seaborn, plotly
**Skills**: Creating effective charts, interactive visualizations, storytelling with data

#### 4. Regression Analysis (10/17/25)
**Presenter**: Ziyue (SUDS)
**Topics**: Linear regression, model evaluation, regularization
**Skills**: Statistical modeling, scikit-learn, model diagnostics

#### 5. Natural Language Processing (10/31/25)
**Presenters**: Preetham + Yufei (DSC)
**Topics**: Text processing, sentiment analysis, transformers
**Skills**: NLTK, spaCy, Hugging Face, text classification

#### 6. Basic Machine Learning (11/14/25)
**Presenters**: Jackson + Andrew (SUDS+DSC)
**Topics**: ML fundamentals, supervised/unsupervised learning, model evaluation
**Skills**: Classification, clustering, cross-validation, feature engineering

### Spring 2026 Workshops

#### 7. Agent Frameworks (01/23/26)
**Presenter**: Preetham (DSC)
**Topics**: AI agents, LangChain, autonomous systems
**Skills**: Building AI agents, tool integration, prompt engineering

#### 8. SQL (02/06/26)
**Presenter**: Tor (DSC)
**Topics**: Database fundamentals, query optimization, data modeling
**Skills**: SQL syntax, joins, aggregations, database design

#### 9. Deep Learning (02/20/26)
**Presenter**: Andrew (DSC)
**Topics**: Neural networks, PyTorch, CNNs, RNNs
**Skills**: Building neural networks, training models, computer vision

#### 10. Reinforcement Learning (03/13/26)
**Presenters**: Andrew + Emily (SUDS+DSC)
**Topics**: RL fundamentals, Q-learning, policy gradients
**Skills**: RL algorithms, OpenAI Gym, agent training

#### 11. Cloud + Big Data (03/27/26)
**Presenter**: Neil P (DSC)
**Topics**: Cloud computing, distributed systems, big data processing
**Skills**: AWS/Azure/GCP, Spark, data pipelines

#### 12. Data Storytelling (04/17/26)
**Presenter**: Joanna (SUDS)
**Topics**: Narrative techniques, audience analysis, presentation skills
**Skills**: Effective communication, dashboard design, business insights

## Learning Objectives

By completing this workshop series, students will be able to:

1. **Technical Skills**:
   - Write clean, maintainable Python code
   - Manipulate and analyze data using pandas and numpy
   - Create effective data visualizations
   - Build and evaluate machine learning models
   - Work with databases using SQL
   - Implement deep learning and reinforcement learning algorithms
   - Deploy applications to the cloud

2. **Analytical Skills**:
   - Formulate data science problems
   - Choose appropriate analytical methods
   - Interpret and validate results
   - Communicate findings effectively

3. **Professional Skills**:
   - Use version control systems
   - Collaborate on data science projects
   - Present technical concepts to diverse audiences
   - Stay current with emerging technologies

## Additional Resources

### Books
- "Python for Data Analysis" by Wes McKinney
- "Hands-On Machine Learning" by Aurélien Géron
- "The Elements of Statistical Learning" by Hastie, Tibshirani, and Friedman
- "Deep Learning" by Ian Goodfellow, Yoshua Bengio, and Aaron Courville

### Online Courses
- Coursera: Machine Learning by Andrew Ng
- edX: MIT Introduction to Computer Science and Programming
- Kaggle Learn: Free micro-courses on data science topics
- Fast.ai: Practical Deep Learning for Coders

### Datasets for Practice
- Kaggle Datasets
- UCI Machine Learning Repository
- Google Dataset Search
- AWS Open Data

### Communities
- Kaggle Community
- Reddit: r/MachineLearning, r/datascience
- Stack Overflow
- GitHub

## Contributing

If you find errors or have suggestions for improvements:

1. Create detailed feedback with specific examples
2. Suggest alternative explanations or exercises
3. Provide additional resources or references
4. Share real-world applications and case studies

## License

These materials are created for educational purposes. Please respect any licensing terms of the datasets and libraries used in the exercises.

## Contact

For questions about specific workshops, please contact the respective presenters listed in the schedule above.

---

*Last updated: August 2025*
*Created for DSC/SUDS Workshop Series 2025-2026*

