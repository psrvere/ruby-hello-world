FROM registry.access.redhat.com/ubi8/ruby-27
USER default
EXPOSE 8080
ARG BUILD_VERSION
ENV BUILD_VERSION=${BUILD_VERSION}
ENV RACK_ENV staging
COPY . /opt/app-root/src/
ENV GEM_HOME ~/.gem
ENV BUNDLE_FROZEN true
RUN bundle install
CMD ["./run.sh"]

USER root
RUN chmod og+rw /opt/app-root/src/db
USER default
