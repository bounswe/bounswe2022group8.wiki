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

# Mobile

### Requirements
Flutter (available [here](https://docs.flutter.dev/get-started/install))

Android Studio (available [here](https://developer.android.com/studio))

git (available [here](https://git-scm.com/downloads))

### Steps to Build and Run

Run the following on the command line:

Clone the repo if not cloned already

`git clone https://github.com/bounswe//bounswe2022group8`

`cd App/mobile`

`flutter run flutter run --dart-define=AWS_ACCESS_KEY_ID={Provided by our team}  --dart-define=AWS_SECRET_ACCESS_KEY={Provided by our team}`

You can find the APK [here](https://drive.google.com/drive/folders/1NaEdDko7TS6xYg-C_MleVoO33yP-qhrz)

If you want to run on emulator, you can create and start and emulator by proceeding this [steps](https://developer.android.com/studio/run/emulator)

When the emulator is started, flutter run command automatically directs to the emulator. Else you can select the emulator after you ran the mobile app.

# Backend

### Requirements

Docker (available [here](https://docs.docker.com/get-docker/))

The provided .env file of the backend.

git (available [here](https://git-scm.com/downloads))

docker-compose (available [here](https://docs.docker.com/compose/install/))

### Steps to Build and Run

Run the following on the command line:

Clone the repo if not cloned already

`git clone https://github.com/bounswe//bounswe2022group8`

`cd App/backend`

Copy the provided .env file of the backend to the backend directory 

As the next step, you should run the docker-compose.yml file with the following command

`docker-compose up -d --build`

Then apply the migrations using the following commands

```
python manage.py makemigrations --settings=backend.settings.production
python manage.py migrate --settings=backend.settings.production
```

You can also refer to the README in the backend folder, see [here](https://github.com/bounswe/bounswe2022group8/tree/master/App/backend)