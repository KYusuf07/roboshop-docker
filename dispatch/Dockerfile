# Stage 1: Build Go binary (requires Go >= 1.25)
FROM golang:1.25-alpine AS builder
WORKDIR /app

# Cache Go module downloads
COPY go.mod go.sum ./
RUN go mod download

# Compile standalone Linux binary
COPY main.go ./
RUN CGO_ENABLED=0 GOOS=linux go build -o dispatch .

# Stage 2: Minimal runtime image
FROM alpine:latest
RUN addgroup -S roboshop && \
    adduser -S -G roboshop -h /app -s /sbin/nologin roboshop
WORKDIR /app
COPY --from=builder /app/dispatch /app/dispatch
RUN chown -R roboshop:roboshop /app
USER roboshop
CMD ["/app/dispatch"]