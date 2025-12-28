\documentclass[12pt,a4paper]{article}

% ---------------- Packages ----------------
\usepackage[margin=1in]{geometry}
\usepackage{setspace}
\usepackage{hyperref}
\usepackage{enumitem}
\usepackage{fancyhdr}
\usepackage{titlesec}
\usepackage{verbatim}

% ---------------- Page Style ----------------
\pagestyle{fancy}
\fancyhf{}
\fancyfoot[C]{\thepage}

\setstretch{1.3}

\titleformat{\section}{\large\bfseries}{\thesection.}{0.5em}{}
\titleformat{\subsection}{\normalsize\bfseries}{\thesubsection.}{0.5em}{}

% ---------------- Document ----------------
\begin{document}

\begin{center}
{\Large \textbf{README – Weapon Detection Web Application}}\\[0.3cm]
{\large (Flask + YOLOv5)}\\[1cm]
\end{center}

% -------------------------------------------------

\section{Introduction}

This document describes the execution process and usage of the Weapon Detection Web Application.  
The application uses a deep learning model based on YOLOv5 to detect weapons in images and videos through a Flask web interface.  
This project is developed as part of the MCA Final Year curriculum.

% -------------------------------------------------

\section{System Requirements}

\subsection{Hardware Requirements}
\begin{itemize}
    \item Processor: Intel i3 or higher
    \item RAM: Minimum 8 GB
    \item Storage: 10 GB free space
\end{itemize}

\subsection{Software Requirements}
\begin{itemize}
    \item Operating System: Windows 10 or above
    \item Python Version: 3.10 or above
    \item Web Browser: Google Chrome / Microsoft Edge
\end{itemize}

% -------------------------------------------------

\section{Technologies Used}

\begin{itemize}
    \item Python
    \item Flask Framework
    \item YOLOv5
    \item PyTorch
    \item OpenCV
    \item Ultralytics Library
\end{itemize}

% -------------------------------------------------

\section{Project Directory Structure}

\begin{verbatim}
fire_monitor/
│
├── app.py
├── requirements.txt
├── README.tex
│
├── templates/
│   └── index.html
│
├── static/
│   ├── style.css
│   ├── images/
│   └── videos/
│
├── Weaponmodel/
│   └── weapon.pt
│
├── yolov5/
\end{verbatim}

% -------------------------------------------------

\section{Installation Steps}

\subsection{Step 1: Install Python}

Download Python from the official website:  
\url{https://www.python.org/downloads/}

During installation, ensure that the option \textbf{Add Python to PATH} is selected.

% -------------------------------------------------

\subsection{Step 2: Open Project Folder}

Open Command Prompt or VS Code Terminal and navigate to the project directory:

\begin{verbatim}
cd D:\fire_monitor
\end{verbatim}

% -------------------------------------------------

\subsection{Step 3: Create Virtual Environment}

\begin{verbatim}
python -m venv venv
\end{verbatim}

% -------------------------------------------------

\subsection{Step 4: Activate Virtual Environment}

\begin{verbatim}
venv\Scripts\activate
\end{verbatim}

After activation, the terminal will display:

\begin{verbatim}
(venv) D:\fire_monitor>
\end{verbatim}

% -------------------------------------------------

\subsection{Step 5: Install Required Packages}

\begin{verbatim}
pip install -r requirements.txt
\end{verbatim}

% -------------------------------------------------

\section{Execution Steps}

\subsection{Run the Application}

Execute the Flask application using the following command:

\begin{verbatim}
python app.py
\end{verbatim}

% -------------------------------------------------

\subsection{Access the Application}

Open a web browser and navigate to:

\begin{verbatim}
http://127.0.0.1:5000
\end{verbatim}

% -------------------------------------------------

\section{Expected Output}

\begin{itemize}
    \item Web interface loads successfully
    \item User can upload image or video files
    \item Weapon detection results are displayed on the screen
\end{itemize}

% -------------------------------------------------

\section{Important Notes}

\begin{itemize}
    \item The trained model file \texttt{weapon.pt} must be present in the \texttt{Weaponmodel} directory
    \item Internet connection is required only during the first model loading
    \item The application runs on CPU and does not require a GPU
\end{itemize}

% -------------------------------------------------

\section{Conclusion}

The Weapon Detection Web Application provides an effective solution for detecting weapons using deep learning techniques.  
The system is easy to execute, understand, and demonstrate, making it suitable for academic and practical applications.

% -------------------------------------------------

\section{Author Details}

\begin{itemize}
    \item \textbf{Name:} M. Sasi Kala
    \item \textbf{Degree:} Master of Computer Applications (MCA)
\end{itemize}

% -------------------------------------------------

\end{document}
