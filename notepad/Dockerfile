# 1. Base image: Debian Linux + Python 3.14
FROM python:3.14-slim

# 2. Set Python runtime options
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

# 3. Set the working directory
WORKDIR /app

# 4. Copy the dependency list
COPY requirements.txt .

# 5. Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# 6. Copy application files and templates
COPY . .

# 7. Document the Flask application port
EXPOSE 5000

# 8. Start the Notepad application
CMD ["python", "app.py"]