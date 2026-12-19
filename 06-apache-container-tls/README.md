# Containerised Apache Web Server with TLS
> Ran Apache httpd in a Docker container, replaced its content, enabled HTTPS with a self-signed certificate, and committed each state as a versioned image. The review found that the private key was baked into the image, and that HTTPS needed a separately published port.

| | |
|---|---|
| **Domain** | Container security, web server configuration, TLS |
| **Environment** | Ubuntu Linux VM (arm64, UTM) running Docker Engine; official `httpd:latest` image (Debian trixie base) |
| **Tools** | `docker pull`, `run`, `cp`, `exec`, `commit`, `restart`, `image ls`; `curl`; `openssl req`; `httpd -t` |
| **Frameworks** | NIST SP 800-53 SC-8 (transmission confidentiality), SC-12 (key management), SC-17 (PKI certificates), CM-2 (baseline configuration), CM-6 (configuration settings); CIS Docker Benchmark (do not store secrets in images) |

## Executive summary
A web server in a container is only as safe as the image it ships in. This test stood up Apache httpd in a container, served custom content, enabled TLS on port 443 with a self-signed certificate, and versioned each state with `docker commit` (`contapache:1.0`, then `contapache:2.0-ssl`). It worked: the custom page was served over HTTP and `httpd -t` reported `Syntax OK` with TLS enabled. A review of the evidence found two gaps that matter in production. The private key was committed into the image layers, so anyone who can pull the image has the key. The first container published only port 80, so HTTPS was not reachable from the host until a new container was started with port 443 mapped.

## Objectives & scope
- Run Apache in a container and prove it serves content on a mapped host port.
- Replace the default page and verify the change.
- Generate a self-signed certificate and enable the TLS virtual host.
- Save each configuration state as a tagged image.

Scope: one container on the author's VM, reached at `localhost`. No public service was exposed.

## Methodology
1. **Run the server.** Pulled the official image and ran it in the background with host port 8090 mapped to container port 80:
   ```bash
   sudo docker pull httpd:latest
   sudo docker run -dit --name contapache -p 8090:80 httpd:latest
   sudo docker ps
   curl localhost:8090          # <html><body><h1>It works!</h1></body></html>
   ```
2. **Replace the content.** Wrote a custom `index.html` with a heredoc, copied it into the DocumentRoot and checked it:
   ```bash
   cat > index.html <<'EOF'
   <html> ... custom page ... </html>
   EOF
   sudo docker cp index.html contapache:/usr/local/apache2/htdocs/index.html
   curl localhost:8090
   sudo docker commit contapache contapache:1.0
   ```
3. **Generate a certificate.** Inside the container, created a 2048-bit RSA key and a one-year self-signed certificate:
   ```bash
   sudo docker exec -it contapache /bin/bash
   apt-get update && apt-get install -y openssl
   mkdir -p /usr/local/apache2/conf/ssl && cd /usr/local/apache2/conf/ssl
   openssl req -x509 -nodes -newkey rsa:2048 \
     -keyout apache.key -out apache.crt -days 365 \
     -subj "/C=US/ST=MA/L=Boston/O=Example/CN=<test-hostname>"
   ls -l          # apache.crt 0644, apache.key 0600
   ```
   The first attempt was typed as `-newkey -rsa:2048` and failed with `unsupported ... Algorithm (-rsa : 0)`. The algorithm name has no leading dash.
4. **Enable TLS.** In `conf/httpd.conf`, uncommented `Include conf/extra/httpd-ssl.conf`. The `mod_ssl` and `socache_shmcb` modules must also be loaded for that file to pass the syntax check below. The included file defines the port 443 virtual host and points `SSLCertificateFile` and `SSLCertificateKeyFile` at the new files. Then checked the syntax and restarted:
   ```bash
   /usr/local/apache2/bin/httpd -t      # Syntax OK
   exit
   sudo docker restart contapache
   sudo docker commit contapache contapache:2.0-ssl
   sudo docker image ls | grep contapache   # 1.0 (147 MB), 2.0-ssl (213 MB)
   ```

## Findings / Results
| Check | Result |
|---|---|
| HTTP on host port 8090 | Default page, then the custom page, served |
| Certificate and key created | `apache.crt` (0644) and `apache.key` (0600), owned by root |
| Apache configuration with TLS | `httpd -t` reports `Syntax OK` |
| Versioned images | `contapache:1.0` and `contapache:2.0-ssl` |
| HTTPS from the host | **Not reachable from the first container,** which was started with `-p 8090:80` only; committing an image does not add port mappings. A later container from `2.0-ssl` was run with `-p 8443:443`, which is the fix. |
| Private key | **Stored in the image.** `apache.key` is in a layer of `2.0-ssl` and in every container started from it. |

`httpd -t` also warned that `ServerName` is not set and that the host name `_default` could not be resolved. Neither stops the server, but setting `ServerName` removes the ambiguity in the certificate check and the logs.

## Detection & mitigation
- **Keep keys out of images.** Mount the certificate and key at run time (`-v ./tls:/usr/local/apache2/conf/ssl:ro` or a Docker or Kubernetes secret) and build the configuration with a Dockerfile rather than `docker commit`. Anyone who could pull `2.0-ssl` should treat this key as exposed. It is a test key, but in production it would have to be revoked and reissued.
- **Detect it.** Scan images for secrets before pushing (`docker history`, or an image or secret scanner in CI).
- **Publish the port that is meant to be served.** `docker run -d -p 8443:443 contapache:2.0-ssl`, then verify with `curl -vk https://localhost:8443` and `openssl s_client -connect localhost:8443`.
- **Use a trusted certificate outside the test.** A self-signed certificate gives encryption without identity, so clients learn to click through warnings. Use an internal CA or ACME.
- **Reduce privilege.** The image runs as root and was configured with `apt-get` inside a running container. A Dockerfile with a pinned base tag, a non-root user and a read-only file system is reproducible and auditable (CM-2).

## Lessons learned
- `docker commit` captures everything in the container, including secrets and the tools installed to create them. That is why images should be built from a Dockerfile.
- A port must be published when the container starts. Enabling TLS inside the container is only half of the job.
- `httpd -t` before each restart turns a configuration mistake into a message rather than an outage.

## Skills demonstrated
Docker, Apache httpd, TLS, OpenSSL, self-signed certificates, X.509, mod_ssl, container image versioning, port publishing, secrets management, configuration validation, NIST SP 800-53, CIS Docker Benchmark

---
**Evidence:** four terminal screenshots exist (server running, content replaced, certificate generated, images tagged). They are withheld because they show the author's name, VM account and a certificate subject containing a student identifier. The commands and outputs above are transcribed from them.
