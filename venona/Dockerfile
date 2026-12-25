FROM octopusdeploy/dhi-golang:1.27.5-alpine3.24-dev@sha256:8df0d582baf85aeaf6b51a8209d7d9d426ade63b62ca6c17c2ec0a3c1b239f68 AS build
RUN apk -U add --no-cache git make ca-certificates && update-ca-certificates
WORKDIR /venona
COPY . .
RUN go mod download -x
RUN go mod verify
RUN make build


FROM octopusdeploy/dhi-alpine-base:3.24@sha256:d52e3f5c2588747569a9bc35eb90db50d06c72277f424a904ed7445e4ecacb7b AS prod
COPY --from=build /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY --from=build /etc/passwd /etc/passwd
COPY --from=build /etc/group /etc/group
WORKDIR /home/venona
RUN chown -R nonroot:nonroot /home/venona \
    && chmod 755 /home/venona
COPY --from=build /venona/venona /usr/local/bin/venona
USER nonroot

ENTRYPOINT [ "venona" ]
CMD [ "start" ]
