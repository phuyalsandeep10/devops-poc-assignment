# Lightweight base image for web app
FROM nginx:alpine

# Remove default nginx content
RUN rm -rf /usr/share/nginx/html/*

# Copy application files
COPY . /usr/share/nginx/html

# Expose port for ECS + ALB
EXPOSE 80

# Start nginx in foreground (required for containers)
CMD ["nginx", "-g", "daemon off;"]