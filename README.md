# Application Performance ML

This project is about using machine learning to understand and predict application performance based on operational metrics.

In a typical application environment, we monitor metrics such as CPU and memory utilization, API response time, request rate, error rate and pod restarts. These metrics help us understand the current health of an application, but they can also be useful for identifying patterns and predicting potential performance issues.

The idea behind this project is to explore how machine learning can be applied to this operational data.

I'll start with a synthetic dataset representing application telemetry and gradually build different machine learning models around it. The initial focus will be on predicting response time using regression and identifying potential performance issues using classification.

As the project progresses, I'll also explore how to take a trained model beyond a Jupyter Notebook and make it usable in a real application environment.

The implementation will cover data analysis, preprocessing, feature engineering, model training, evaluation and deployment.

**Technologies**

Python, Pandas, NumPy, Matplotlib, Scikit-learn, Jupyter Notebook, MLflow, FastAPI, Docker, Kubernetes and Microsoft Azure.

**Planned work**

- Generate and analyse application telemetry data.
- Understand relationships between application metrics.
- Build and evaluate regression models.
- Experiment with classification models.
- Improve model performance and validate results.
- Track experiments using MLflow.
- Expose predictions through a REST API.
- Containerize and deploy the application using Docker and Kubernetes.
- Explore automation and monitoring as part of the MLOps workflow.

This is a work in progress. I'll be adding the implementation and documenting the learnings as I build it.
