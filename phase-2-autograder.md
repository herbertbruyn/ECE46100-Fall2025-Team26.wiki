## notes on using autograder
alright, this is the full outline of what happens to our code when a commit is pushed to main, and how to use it with the autograder:
1. a pull request is opened. the pytest github action runs on the PR and will fail if any of the tests fail with the changes made in the PR. this has nothing to do with merge conflict, despite the fact that it shows a red X on the PR if the tests fail.
    - also the tests have never gotten anywhere near passing, so this always fails
2. when the pull request is merged, the github actions to deploy the frontend and backend are triggered
    - the frontend is built into a static site then copied over to the s3 bucket it is served from
    - the backend is built into a docker image, pushed to the amazon ecr, and then pulled to the ec2 instance and ran
3. now, as long as neither of the deployment actions had any issues (it's possible for it to break during deployment and the github action still shows success), the new code is deployed
4. to run it through the autograder, send a POST request to `http://dl-berlin.ecn.purdue.edu/api/phase2/schedule`, with two values in the body: github token and our group number. (make sure you are connected to the VPN)
5. then there are a few places to collect results and logs from the autograder:
    - `/last_run` endpoint works just like the last autograder, it gives little other than the scores and the path to the log file (which you need to get the detailed logs)
    - `/log/download` is the endpoint to download the detailed logs for the run. you have to provide the path to the logs from above in the request body
    - **likely most useful:** you can also get the logs of the docker container on the ec2 instance, i can set you guys up so that it is very easy to ssh in and should take one command to see the logs
        - ssh token: i'll give it to u guys
        - ssh config file: i can also give u something to put in here so you can just `ssh ec2` to connect with to the correct host with the username, token etc
        - logs command: `docker logs backend` is the command you want to run. it will print all logs for the `backend` container, which is our application
            - p.s. you can use all other docker commands and even linux commands here, the ec2 instance is just a linux computer basically

