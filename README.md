# GitHub Replica powered by myGit

![MERN Stack](https://img.shields.io/badge/Stack-MERN-blue.svg)
![AWS S3](https://img.shields.io/badge/Storage-AWS%20S3-orange.svg)


A full-stack GitHub Replica, powered by **myGit** — a custom version control system built entirely from scratch. This project combines a React frontend with a Node.js backend to handle raw file streams, commit hashing, and cloud storage integrations.

## ✨ Key Features

* **Custom Version Control (`.myGit`):** Implemented a proprietary version control system from the ground up. It tracks file changes, manages a hidden `.myGit` directory, and supports core VCS commands like `init`, `add`, `commit`, `push`, `pull`, and `revert`.
* **Cloud Storage Integration:** Utilizes **AWS S3** for scalable, reliable storage of version-controlled commits and raw file blobs.
* **Database Management:** Integrates **MongoDB** to track user metadata, repository structures, and pull request histories seamlessly.
* **Full-Stack Architecture:** A decoupled MERN stack architecture providing a clean RESTful API bridging the React frontend and the custom VCS backend.

## 🛠️ Tech Stack

* **Frontend:** React.js, HTML5, CSS3
* **Backend:** Node.js, Express.js
* **Database:** MongoDB (Mongoose)
* **Cloud & Infrastructure:** AWS SDK (Amazon S3)
* **Authentication & Security:** JWT (JSON Web Tokens), bcryptjs

## 🚀 Getting Started

Follow these instructions to set up the project locally on your machine.

### Prerequisites
* [Node.js](https://nodejs.org/en/) (v16 or higher)
* [MongoDB](https://www.mongodb.com/) (Local instance or MongoDB Atlas)
* AWS Account (Optional, if you wish to test the S3 push/pull functionality)

### Installation

1. **Clone the repository** (or download and extract the ZIP)
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   cd your-repo-name
   ```

2. **Install Backend Dependencies**
   ```bash
   cd backend
   npm install
   ```

3. **Install Frontend Dependencies**
   ```bash
   cd ../frontend
   npm install
   ```

### Configuration

Create a `.env` file in the `backend` directory and add your environment variables. 
*(If you do not have AWS credentials, the local `.myGit` commits will still function locally!)*

```env
PORT=5000
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.mongodb.net/githubclone
```

### Running the Application

**Start the Backend Server:**
```bash
cd backend
npm start
```

**Start the Frontend Client:**
```bash
cd frontend
npm start
```

The frontend will start on `http://localhost:3000` and communicate with the backend API.

## 🧠 How the Custom VCS Works

Unlike standard applications that just wrap Git commands in `exec()`, this project implements the core logic of a version control system manually:
1. **Init:** Generates a hidden `.myGit` directory to track project state.
2. **Add:** Copies modified files into a local staging area.
3. **Commit:** Hashes the staged files and locks them into an immutable commit snapshot.
4. **Push/Pull:** Synchronizes local snapshots with the remote AWS S3 bucket.

## 👨‍💻 Author

**Anshu Nandi**

---
*If you like this project, feel free to leave a ⭐!*
