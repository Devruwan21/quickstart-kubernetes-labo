FROM busybox:1.37
ARG VERSION=1
ENV VERSION=${VERSION}
COPY index.cgi /www/index.cgi
COPY httpd.conf /etc/httpd.conf
EXPOSE 8080
CMD ["httpd", "-f", "-p", "8080", "-h", "/www"]
