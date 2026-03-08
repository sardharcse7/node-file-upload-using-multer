# File Upload API

A simple file upload server built with Node.js, Express, and Multer.

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express 5
- **File Upload:** Multer 2

## Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher)

## Getting Started

### 1. Clone the repository

```bash
git clone <repository-url>
cd fileupload
```

### 2. Install dependencies

```bash
npm install
```

### 3. Create the uploads directory

```bash
mkdir -p uploads
```

### 4. Start the server

```bash
node server.js
```

The server runs at **http://localhost:3000**.

## API Endpoint

| Method | Endpoint  | Description        | Body Type   | Field Name |
|--------|-----------|--------------------|-------------|------------|
| POST   | `/upload` | Upload a single file | `multipart/form-data` | `file` |

### Example Request

**Using curl:**

```bash
curl -X POST http://localhost:3000/upload \
  -F "file=@/path/to/your/image.jpg"
```

**Using Postman:**

1. Set method to **POST** and URL to `http://localhost:3000/upload`
2. Go to the **Body** tab
3. Select **form-data**
4. Add a key named `file`, set its type to **File**, and choose a file

### Example Response

```json
{
  "message": "File is uploaded Successfully",
  "file": {
    "fieldname": "file",
    "originalname": "image.jpg",
    "encoding": "7bit",
    "mimetype": "image/jpeg",
    "destination": "uploads/",
    "filename": "1772948272907-image.jpg",
    "path": "uploads/1772948272907-image.jpg",
    "size": 102400
  }
}
```

## How It Works

- Files are uploaded to the `uploads/` directory.
- Each file is renamed with a timestamp prefix (`Date.now()`) to avoid name collisions.
- The server accepts a single file per request under the field name `file`.

## Project Structure

```
fileupload/
├── uploads/          # Uploaded files are stored here
├── server.js         # App entry point
├── package.json
└── .gitignore
```

## License

ISC
