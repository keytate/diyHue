# This image just moves the correct bins to a specific folder.
# Can also be used to compile the binaries (for an even better experience)
FROM busybox AS binselector
WORKDIR /opt/hue-emulator

# Architecture automatically set by docker eg. linux/amd64, linux/arm/v7, linux/arm64
ARG TARGETPLATFORM

# ============================ Actual image from here ====================
FROM python:3.15-slim AS prod
WORKDIR /opt/hue-emulator
ARG TARGETPLATFORM

COPY requirements.txt ./

## Install requirements
# Python 3.15 comes from the python:3.15-slim base (Debian trixie, OpenSSL 3.5);
# gcc and libc6-dev are only there to build any wheel without a cp315 build.
RUN apt update \
    && apt install --no-install-recommends -y \
        ca-certificates curl unzip gcc libc6-dev \
        openssl nmap psmisc iproute2 bluez bluetooth libcoap3-bin faketime \
    && python3 -m pip install -r requirements.txt --no-cache-dir \
    && python3 -m pip uninstall -y pip setuptools wheel \
    && apt purge -y gcc libc6-dev \
    && apt autoremove -y \
    && rm -rf /var/lib/apt/lists/*

## Install diyHue
COPY ./BridgeEmulator/flaskUI/ /opt/hue-emulator/flaskUI/
COPY ./BridgeEmulator/functions/ /opt/hue-emulator/functions/
COPY ./BridgeEmulator/lights/ /opt/hue-emulator/lights/
COPY ./BridgeEmulator/sensors/ /opt/hue-emulator/sensors/
COPY ./BridgeEmulator/HueObjects/ /opt/hue-emulator/HueObjects/
COPY ./BridgeEmulator/services/ /opt/hue-emulator/services/
COPY ./BridgeEmulator/configManager/ /opt/hue-emulator/configManager/
COPY ./BridgeEmulator/logManager/ /opt/hue-emulator/logManager/
COPY ./BridgeEmulator/HueEmulator3.py /opt/hue-emulator/
COPY ./BridgeEmulator/githubInstall.sh /opt/hue-emulator/

## Install the web interface
RUN curl -sL https://github.com/diyhue/diyHueUI/releases/latest/download/DiyHueUI-release.zip -o diyHueUI.zip \
    && mkdir diyhueUI \
    && unzip -qo diyHueUI.zip -d diyhueUI \
    && rm diyHueUI.zip \
    && mv diyhueUI/dist/index.html flaskUI/templates/ \
    && cp -r diyhueUI/dist/assets flaskUI/ \
    && rm -r diyhueUI

## Copy correct (compiled) C file from previous image
COPY ./BridgeEmulator/genCert.sh ./BridgeEmulator/openssl.conf /opt/hue-emulator/

## Change Docker script permissions
RUN chmod +x /opt/hue-emulator/genCert.sh

## Expose ports
EXPOSE 80 443 1900/udp 1982/udp 2100/udp

CMD [ "python3", "-u", "/opt/hue-emulator/HueEmulator3.py", "--docker" ]
