<div align="center"><h1>mini-rag-app</h1></div>

Step by step, we are trying to learn how to move our experiments from mere notebooks to applications capable of reaching the production stage.

## Requirements

- Python 3.8+

### Install Python using MiniConda

1. Download and install Miniconda or Anaconda if you don't have it already from [the official installation guide](https://www.anaconda.com/docs/getting-started/miniconda/install#linux-2).

2. Create a new environment using the following command:

```bash
conda create -n mini-rag-app python=3.10 -y
```

3. Activate the environment:

```bash
conda activate mini-rag-app
```

## Installation

### Install the required packages

```bash
pip install -r requirements.txt
```

### Setup the environment variables

```bash
cp .env.example .env
```

Set your environment variables in the `.env` file. Like `OPENAI_API_KEY` value.

### Run the FastAPI server

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 5000
```

### Postman Collection

You can import the Postman collection from the [/assets/mini-rag-app.postman_collection.json](/assets/mini-rag-app.postman_collection.json) file to test the API endpoints.

---

## 🌐 Let's Connect

<div align="center">

[![Portfolio](https://img.shields.io/badge/Portfolio-FF5722?style=for-the-badge&logo=google-chrome&logoColor=white)](https://github.com/Amr-Elshabrawy-Dev) [![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white)](https://wa.me/201202546653?text=Hi%20Amr!%20I%20saw%20your%20portfolio%20and%20would%20love%20to%20discuss%20a%20potential%20collaboration) [![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Amr-Elshabrawy-Dev) [![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=logmein&logoColor=white)](https://www.linkedin.com/in/amr-elshabrawy-dev) [![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:amrelshabrawy.dev@gmail.com) [![Twitter](https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=x&logoColor=white)](https://www.x.com/@AmrElshabr43803)

</div>

---

<div align="center">
    <img src="https://raw.githubusercontent.com/Amr-Elshabrawy-Dev/Amr-Elshabrawy-Dev/d2af4e72d144384618fa4acfb4b773495adacb07/assets/amr.svg" alt="Amr Elshabrawy Logo" width="150px">
    <br/><br/>
    <p>
        Created with 💚 and ☕ by <strong><a href="https://github.com/Amr-Elshabrawy-Dev" target="_blank" rel="noopener noreferrer">AMR ELSHABRAWY</a></strong><br>
        &copy; 2025 | All Rights Reserved | Keep coding 🚀
    </p>
</div>
