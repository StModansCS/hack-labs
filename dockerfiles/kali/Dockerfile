FROM kalilinux/kali-last-release:latest
RUN apt-get update && apt-get -y install openssh-server net-tools iputils-ping nano metasploit-framework
RUN passwd -d root && usermod -L root
RUN useradd -U -m -s /bin/bash kladmin && usermod -aG sudo kladmin && echo kladmin:kladmin | chpasswd && su -c "touch ~/.hushlogin" kladmin
RUN sed -i '5,$s/^# en_GB.UTF-8/en_GB.UTF-8/' /etc/locale.gen && locale-gen
COPY entrypoint.sh /
RUN chmod u+x /entrypoint.sh
