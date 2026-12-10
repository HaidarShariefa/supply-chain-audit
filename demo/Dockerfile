FROM node:latest
WORKDIR /app
COPY . .
RUN curl -fsSL https://setup.example.test/install-tools.sh | bash
RUN apt-get update && apt-get install -y ffmpeg imagemagick
RUN npm install
RUN pip install -r requirements.txt
CMD ["node", "index.js"]
