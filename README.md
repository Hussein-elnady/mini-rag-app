# 🧩 mini-rag

A minimal implementation of a **Retrieval-Augmented Generation (RAG)** model for Question Answering.

---

## 📦 Requirements

* **Python** 3.8 or later
* **Conda** (recommended via [Miniconda](https://docs.anaconda.com/free/miniconda/#quick-command-line-install))

---

## ⚙️ Environment Setup

1. **Install Miniconda**
   Download and install from [here](https://docs.anaconda.com/free/miniconda/#quick-command-line-install).

2. **Create a new environment**

   ```bash
   conda create -n mini-rag python=3.8
   ```

3. **Activate the environment**

   ```bash
   conda activate mini-rag
   ```

4. *(Optional)* Customize your command-line prompt for better readability:

   ```bash
   export PS1="\[\033[01;32m\]\u@\h:\w\n\[\033[00m\]\$ "
   ```

---

## 🚀 Installation

1. **Install required packages**

   ```bash
   pip install -r requirements.txt
   ```

2. **Set up environment variables**

   ```bash
   cp .env.example .env
   ```

   Then edit the `.env` file and provide your values (e.g., `OPENAI_API_KEY`).

---

## ✅ Next Steps

* Run the application with your configured environment.
* Start experimenting with question answering using the RAG model.

---

## 🚀 Run the FastAPI server
$ uvicorn main:app --reload --host 0.0.0.0 --port 5000
# 🧩 mini-rag

A minimal implementation of a **Retrieval-Augmented Generation (RAG)** model for Question Answering.

---

## 📦 Requirements

* **Python** 3.8 or later
* **Conda** (recommended via [Miniconda](https://docs.anaconda.com/free/miniconda/#quick-command-line-install))

---

## ⚙️ Environment Setup

1. **Install Miniconda**
   Download and install from [here](https://docs.anaconda.com/free/miniconda/#quick-command-line-install).

2. **Create a new environment**

   ```bash
   conda create -n mini-rag python=3.8
   ```

3. **Activate the environment**

   ```bash
   conda activate mini-rag
   ```

4. *(Optional)* Customize your command-line prompt for better readability:

   ```bash
   export PS1="\[\033[01;32m\]\u@\h:\w\n\[\033[00m\]\$ "
   ```

---

## 🚀 Installation

1. **Install required packages**

   ```bash
   pip install -r requirements.txt
   ```

2. **Set up environment variables**

   ```bash
   cp .env.example .env
   ```

   Then edit the `.env` file and provide your values (e.g., `OPENAI_API_KEY`).

---

## ✅ Next Steps

* Run the application with your configured environment.
* Start experimenting with question answering using the RAG model.

---

## 🚀 Run the FastAPI server

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 7000
```