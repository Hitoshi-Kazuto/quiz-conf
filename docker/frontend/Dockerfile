# syntax=docker/dockerfile:1
# ============================================================
# QuizGenerator Frontend — Multi-stage Dockerfile
# React (CRA) + Nginx
#
# Requires named build context "quiz_conf" pointing to
# Quiz_Conf/docker/frontend/ (for nginx.conf).
# ============================================================

# ---------- Stage 1: Build ----------
FROM node:20-alpine AS build

WORKDIR /app

# Accept API base URL as a build argument
ARG REACT_APP_API_BASE_URL=http://localhost:8000
ENV REACT_APP_API_BASE_URL=$REACT_APP_API_BASE_URL

# Install dependencies first (better layer caching)
COPY package.json package-lock.json ./
RUN npm ci --production=false

# Copy source and build
COPY . .
RUN npm run build

# ---------- Stage 2: Serve ----------
FROM nginx:1.25-alpine AS serve

# Remove default nginx config
RUN rm /etc/nginx/conf.d/default.conf

# Copy custom nginx config from the quiz_conf named build context
# In CI:             --build-context quiz_conf=.quiz-conf/docker/frontend
# In docker-compose: additional_contexts: quiz_conf: ./docker/frontend
COPY --from=quiz_conf nginx.conf /etc/nginx/conf.d/quiz-frontend.conf

# Copy build output from previous stage
COPY --from=build /app/build /usr/share/nginx/html

# Non-root user (nginx image already has nginx user)
RUN chown -R nginx:nginx /usr/share/nginx/html && \
    chown -R nginx:nginx /var/cache/nginx && \
    chown -R nginx:nginx /var/log/nginx && \
    touch /var/run/nginx.pid && \
    chown nginx:nginx /var/run/nginx.pid

USER nginx

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=5s --start-period=5s --retries=3 \
    CMD wget -qO- http://localhost:80/ || exit 1

CMD ["nginx", "-g", "daemon off;"]
