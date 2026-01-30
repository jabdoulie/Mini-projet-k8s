# -------- Stage 1: Build Angular --------
FROM node:20-alpine AS build

WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm install
COPY . .
# Builder le projet Angular correctement
RUN npx ng build  --project inventory-frontend

# -------- Stage 2: Nginx --------
FROM nginx:1.25-alpine

COPY --from=build /app/dist/inventory-frontend/browser/ /usr/share/nginx/html/
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
