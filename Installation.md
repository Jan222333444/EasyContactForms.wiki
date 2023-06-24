# Installation Guide

This steps provide a basic setup for running either in productive environments or as development environment.

## Requirements

- A Server with Java 17 or higher
- If redirect to email is active:
    - Email account with activated SMTP access as service account
    - Email address of the recipient

### Recommended
- A SSL Certificate for your domain

## Productive Setup

1. Download the latest stable release from [Github Releases](https://github.com/Jan222333444/EasyContactForms/releases)

2. Put the `EasyContactForms-X.X.X.jar` into the destination directory

3. Run the jar file with `java -jar EasyContactForms-X.X.X.jar`

4. Edit the `config/application.properties` by your needs
    - to deactivate redirect to email set the property `redirect.mode` to `none`
    - change the SMTP-Settings for redirecting if used:
        - activate SSL with setting the option `mail.smtp.ssl.enable` to true
        - the property `mail.user.name` is the login name of the service account to send emails
        - `mail.user.address` is the property defining the email address of the needed service account
        - `mail.user.displayName` can be choosen freely
        - `mail.user.password` is the password to the service account
        - `mail.recipient.address` is the address of the recipient of the redirected requests
        - `mail.smtp` settings are dependend on your email provider/your email server, please look these up on the information website of your provider (e.g. [Gmail](https://www.digitalocean.com/community/tutorials/how-to-use-google-s-smtp-server) )
    - set server settings and Certificate for HTTPS:
        - `server.port` sets the port of the endpoint, it needs to be unoccupied for the application to start
        - the properties `server.ssl.certificate` and `server.ssl.certificate-private-key` are for encrypting traffic with the server:
            - if available use a certificate for your domain and add the paths to the files here.
            - if not generate a so called "self-signed" certificate with the Makefile target `sslCertificate`

## Developement Setup

The development infrastructure is designed for Linux systems only.

Requirements:
    - Make
    - Docker with docker compose



1. Clone the repository onto your local machine 

2. Start the smtp4dev server via docker compose

3. Copy the `dev.application.properties` into the `application.properties` inside the config directory

4. Run `./gradlew bootRun` to start up the application



