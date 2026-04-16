# Используем образ Node.js для сборки
FROM node:18-alpine

# Устанавливаем рабочую директорию
WORKDIR /app

# Копируем зависимости
COPY package*.json ./

# Устанавливаем зависимости
RUN npm ci

# Копируем исходный код
COPY . .

# Открываем порт Vite
EXPOSE 8954

# Запускаем дев-сервер
CMD ["npm", "run", "dev"]