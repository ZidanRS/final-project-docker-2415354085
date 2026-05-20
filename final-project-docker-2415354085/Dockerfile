# Gunakan image node versi alpine yang lebih ringan
FROM node:18-alpine

# Set working directory di dalam container
WORKDIR /app

# Copy package.json dan install dependency
COPY package*.json ./
RUN npm install --production

# Copy semua source code
COPY . .

# Expose port aplikasi
EXPOSE 3000

# Jalankan aplikasi
CMD ["node", "app.js"]