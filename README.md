# 📄 PDF Merger using PyPDF2

A simple command-line Python application that merges multiple PDF files into a single PDF using the **PyPDF2** library.

## 🚀 Features

- Merge any number of PDF files.
- User-friendly command-line interface.
- Creates a single merged PDF.
- Lightweight and easy to use.
- Built using the PyPDF2 library.

---

## 🛠️ Technologies Used

- Python 3.13.7
- PyPDF2

---

## 📁 Project Structure

```
PDF-Merger/
│
├── main.py
├── PDF1.pdf
├── PDF2.pdf
├── PDF3.pdf
├── merged_pdf.pdf
└── README.md
```

---

## 📥 Installation

### Clone the repository

```bash
git clone https://github.com/your-username/PDF-Merger.git
```

### Navigate to the project directory

```bash
cd PDF-Merger
```

### Install the required library

```bash
pip install PyPDF2
```

---

## ▶️ How to Run

Run the Python script:

```bash
python main.py
```

The program will ask:

```
How many PDFs do you want to merge?
```

Enter the number of PDF files.

Example:

```
How many PDFs do you want to merge?
3
```

Next, enter the name of each PDF file.

Example:

```
Enter the name of PDF 1 : PDF1.pdf
Enter the name of PDF 2 : PDF2.pdf
Enter the name of PDF 3 : PDF3.pdf
```

After successful execution, a new file named

```
merged_pdf.pdf
```

will be created in the project directory.

---

## 💻 Source Code

```python
from PyPDF2 import PdfWriter

merger = PdfWriter()
pdfs = []

n = int(input("How many PDFs do you want to merge? "))

for i in range(n):
    name = input(f"Enter the name of PDF {i + 1} : ")
    pdfs.append(name)

for pdf in pdfs:
    merger.append(pdf)

merger.write("merged_pdf.pdf")
merger.close()
```

---

## 📌 Sample Input

```
How many PDFs do you want to merge?
3

Enter the name of PDF 1 : PDF1.pdf
Enter the name of PDF 2 : PDF2.pdf
Enter the name of PDF 3 : PDF3.pdf
```

## 📌 Output

```
merged_pdf.pdf
```

containing all the pages from the selected PDF files in the same order they were entered.

---

## 📚 Concepts Used

- Python Lists
- Loops
- User Input
- File Handling
- PyPDF2 Library
- PDF Manipulation

---

## ⚠️ Requirements

- Python 3.8 or above
- PyPDF2 installed
- All PDF files should exist in the same directory as `main.py` (or provide the correct file path).

---

## 🔮 Future Improvements

- Graphical User Interface (Tkinter)
- Drag and Drop PDF selection
- File picker dialog
- Merge PDFs from different folders
- Password-protected PDF support
- Progress indicator
- Custom output filename
- Rearrange PDFs before merging

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository.
2. Create a new branch.
3. Commit your changes.
4. Push the branch.
5. Open a Pull Request.

---

⭐ If you found this project useful, don't forget to star the repository!
