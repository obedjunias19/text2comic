<div align="center">

<h1 align="center">Text2Comic</h1>

  <p align="center">
    We transform your ideas into stories...
  </p>
</div>

<br/>

## Project Idea
* Text2Comic is a web application that utilizes Stable Diffusion to transform ordinary texts into visually captivating comic strips. 

<br/>

## Our Approach

1. **User Input Handling**: User enters a text prompt on the frontend (Next.js) and submits it. On submission, the backend (Flask) validates the input and enqueues it onto a Google Pub/Sub Message Queue.

2. **Request Distribution**: The Message Queue distributes requests to available worker nodes.
Worker nodes are managed within a Kubernetes cluster to ensure balanced workloads.

3. **Text Processing and Image Generation**: Worker nodes process the input using the Open AI API to parse the text and create a stpry. We then use a Stable Diffusion model to convert this story into a comic-style visual.

4. **Image Storage and Retrieval**: Generated images are uploaded to Google Cloud Storage and metadata, including user information and image URLs, are stored in a MongoDB database. 

5. **Caching**:Redis Cache stores the prompt and the URL of the generated image for quicker access, reducing the need for re-computation.

6. **User Access**: Users retrieve generated images via Flask, which fetches them from either the google cloud storage after image generation or from the cache if already the same prompt has been used earlier.

<br/>

## Challenges We Faced
During the development of Text2Comic, we encountered and overcame several challenges, including:

* Faced challenges in setting up the Kubernetes cluster, particularly with pod scaling and networking configurations
* Encountered issues with Pub/Sub message handling, Fixed these by refining subscription configurations and abstracting Pub/Sub from the backend.
* Saving and organizing generated image and showing it to on the frontend.

<br/>

## Technologies We Used

* ![Nextjs](https://img.shields.io/badge/next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
* ![Flask](https://img.shields.io/badge/flask-%23000.svg?style=for-the-badge&logo=flask&logoColor=white)
* ![Google Cloud](https://img.shields.io/badge/GoogleCloud-%234285F4.svg?style=for-the-badge&logo=google-cloud&logoColor=white)
* ![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white)
* ![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
* ![MongoDB](https://img.shields.io/badge/-MongoDB-13aa52?style=for-the-badge&logo=mongodb&logoColor=white)
* ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=Kubernetes&logoColor=white)


<br/>


<br/>

## Installation and Setup Guide

To use text2comic, you will require a Stable Diffusion key which can be acquired from:
(https://beta.dreamstudio.ai/account)

1. Clone the repo: `https://github.com/cu-csci-4253-datacenter-fall-2024/finalproject-final-project-team-39.git`

### Install Next.js Frontend

1. Change directory to client by `cd client`
2. Install npm packages by running `npm i`
3. Start the dev server by running `npm run dev`

### Install the Flask backend

1. Change directory to server by `cd server`
2. Create a `.env` file and enter Open AI and Stable Diffusion API keys in the following format:
  `OPEN_AI_API = '<your-api-key>'`
  `STABLE_DIFFUSION_API = '<your-api-key>'`
3. Install the required packages using `pip install -r requirements.txt`
4. Run the flask server using `flask --app main run`

### Running Pub/Sub Worker

1. Change directory to worker by `cd server/worker`
2. Install the required packages using `pip install -r requirements.txt`
3. Run the worker usimg `python worker.py`.

The frontend will be accessible at `localhost:5000`.

### Running the application on a Kubernetes cluster

To run this application on a Kubernetes cluster, navigate to the respective folders and run the commands mentioned.

#### Client

```
kubectl apply -f frontend-service.yaml
kubectl apply -f frontend-deployment.yaml
```

#### Server

```
kubectl apply -f server-service.yaml
kubectl apply -f server-deployment.yaml
```

#### Worker

```
kubectl apply -f worker-service.yaml
kubectl apply -f worker-deployment.yaml
```

Upon deployment, run the command `kubectl get svc` and access the external IP corresponding to the frontend service.

<br/>

## Team Members

1. Obed Junias
2. Sahasraditya Thyadi