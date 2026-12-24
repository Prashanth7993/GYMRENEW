FROM n8nio/n8n:latest

ENV NODE_ENV=production
ENV N8N_LISTEN_ADDRESS=0.0.0.0
ENV N8N_PROTOCOL=https
ENV GENERIC_TIMEZONE=Asia/Kolkata
ENV TZ=Asia/Kolkata

EXPOSE 80

ENTRYPOINT ["/bin/sh", "-c"]
CMD ["ulimit -n 65536; export N8N_PORT=${PORT:-80}; exec n8n start"]