# ML Deployment Template

**This project is built for anyone who wants to quickly and easily deploy a machine learning model as an API.**

It's specially designed with Docker so that your development and deployment environments are identical. It also allows for zero-downtime re-deployments using Taefik. This makes the process of continuously updating the code for your deployed model very smooth. Also, the fact that everything is Docker-based means you can easily translate this into the CI/CD pipeline of your choice (the [`docker-compose.yml` file](https://github.com/RishabhMalviya/ml-deployment-template/blob/master/docker-compose.yml) has configurations for two basic CI/CD stages - testing and deployment).

## Getting Started
This section will server as a quick overview. The default functionality already present in the project is there as an example which you can mimic.

### Adding Your Code
1. Inject your ML code in the `./model` directory. By default, the directory comes pre-loaded with code for sentence comparison using a BERT sentence encoder.
2. Specify your endpoints in `app.py`. The default sentence comparison functionality is exposed from [this endpoint](https://github.com/RishabhMalviya/ml-deployment-template/blob/master/app.py#L109) in the `app.py` file. It also contains [a dummy endpoint](https://github.com/RishabhMalviya/ml-deployment-template/blob/master/app.py#L56) for quick testing.
3. Optionally, write the corresponding test cases in the `./api/tests/test_app.py`.

### Deploying to Your Server
1. Make sure you have Docker, docker-compose, and git installed on your Linux server. 
2. SSH into the server and clone your code 
3. Run `deploy.sh` from the root of the cloned repository. 

That's literally it! 

You can re-deploy whenever you want with zero-downtime by running this script. To get a better understanding of what this script does, refer to the Medium post above.

## Local Development Environment
One of the most powerful things about this template is that you can spin up a local development environment that will mimic your deployment exactly. This is possible because of Docker and docker-compose.

1. Create a `.env` file with the appropriate values for the environment variables (refer to `.env.template`). It is gitignored by default, so your local values for the environment variables won't be pushed to the remote repo.
2. Run `docker-compose up -d recommender-dev`
3. Access the terminal of the local dev container with `docker exec -it recommender-dev bash`. You can now use it just like a terminal on your local machine.

The following commands can be run from within the container for different purposes:
* To bring up the API: `uvicorn --host 0.0.0.0 --port 80 app:app`
* To run the unit testing suite: `python3 -m pytest`
* To run a Jupyter Notebook (without authentication): `jupyter notebook --ip 0.0.0.0 --port 5000 --allow-root --NotebookApp.token='' --NotebookApp.password=''`

Note that you will have to be connected to the interpreter `/usr/bin/python3` from inside this container (`recommender-dev`). This is possible in PyCharm Professional and VSCode (with the Remote Containers extension).

### Debugging API Calls
The code under the main-guard (`if __name__ == "__main__"`) in `app.py` can be used to debug the API. 

It will bring up the API, create a test client and send the request to the API. If you've set breakpoints in your code, the processing of that request can be debugged with those breakpoints.
