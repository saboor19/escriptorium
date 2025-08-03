# Use Python 3.8 slim as base
FROM python:3.8-slim

# Avoids Python writing .pyc files to disc
ENV PYTHONDONTWRITEBYTECODE 1
# Ensures stdout and stderr are flushed
ENV PYTHONUNBUFFERED 1
ENV DEBIAN_FRONTEND=noninteractive

# Create working directory
WORKDIR /usr/src/app

# Install system dependencies
RUN apt-get update -qq && \
    apt-get install -y --no-install-recommends \
    netcat-traditional \
    jpegoptim \
    pngcrush \
    libvips \
    libffi-dev \
    build-essential \
    git \
    default-jre \
    default-jdk \
    ant && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

# Add a non-root user
RUN addgroup --system uwsgi && \
    adduser --system --no-create-home --ingroup uwsgi uwsgi

# Upgrade pip
RUN pip install --upgrade pip

# Copy and install Python dependencies
COPY ./requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt

# Copy the rest of the application
COPY . .

# Ensure entrypoint has executable permissions
RUN chmod +x /usr/src/app/entrypoint.sh

# Set entrypoint
ENTRYPOINT ["/usr/src/app/entrypoint.sh"]
