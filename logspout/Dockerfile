FROM gliderlabs/logspout:v3.2.14 AS logspout
FROM alpine:3.24

COPY --from=logspout /bin/logspout /bin/logspout
ENV SYSLOG_FORMAT rfc3164
ADD ./bootstrap.sh /bin/bootstrap.sh
RUN chmod a+x /bin/bootstrap.sh


ENTRYPOINT ["/bin/bootstrap.sh"]