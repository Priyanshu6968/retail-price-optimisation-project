# retail-price-optimisation-project7\
##  Installation & Setup

```bash
# Clone the project repository
git clone https://github.com/Priyanshu6968/retail-price-optimisation-project.git
cd retail-price-optimization-mlops

# Install required libraries
pip install -r requirements.txt

# (Optional) Set up ZenML server & integrations
pip install zenml["server"]
zenml up
zenml integration install mlflow -y
zenml integration install bentoml
zenml experiment-tracker register mlflow_tracker --flavor=mlflow
zenml model-deployer register bentoml_deployer --flavor=bentoml
zenml stack register local_bentoml_stack \
    -a default -o default \
    -d bentoml_deployer \
    -e mlflow_tracker \
    --set

