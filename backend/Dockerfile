FROM node:18-bookworm
WORKDIR /app

#Python
RUN apt-get update && \
    apt-get install -y python3 python3-venv ffmpeg && \
    rm -rf /var/lib/apt/lists/*

RUN python3 -m venv /app/.venv
RUN /app/.venv/bin/pip install spotdl

#Node.js
COPY package*.json ./
RUN npm install

COPY . .    

EXPOSE 3333
CMD ["npm", "start"]

