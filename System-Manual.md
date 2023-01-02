# Frontend

### Requirements
Docker (available [here](https://docs.docker.com/get-docker/))

git (available [here](https://git-scm.com/downloads))

The provided .env file of the frontend.

### Steps to Build and Run

Run the following on the command line:

Clone the repo if not cloned already

`git clone https://github.com/bounswe//bounswe2022group8`

`cd App/frontend`

Copy the provided .env file of the frontend to the frontend directory (bounswe2022group8/App/frontend)

`docker build -t frontend .`

`docker run -d -p 80:80 frontend `

After running these commands, the frontend will be available at: http://localhost. 

You can also access the readme file at https://github.com/bounswe/bounswe2022group8/tree/master/App/frontend.