FROM stmodanscs/metasploitable2:base
RUN passwd -d root && usermod -L root
COPY entrypoint.sh /
RUN chmod u+x /entrypoint.sh
