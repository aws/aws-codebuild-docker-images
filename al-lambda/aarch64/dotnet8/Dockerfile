# Copyright 2020-2023 Amazon.com, Inc. or its affiliates. All Rights Reserved.
#
# Licensed under the Amazon Software License (the "License"). You may not use this file except in compliance with the License.
# A copy of the License is located at
#
#    http://aws.amazon.com/asl/
#
# or in the "license" file accompanying this file.
# This file is distributed on an "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, express or implied.
# See the License for the specific language governing permissions and limitations under the License.

FROM public.ecr.aws/lambda/dotnet:8-arm64 AS core

# Refresh the CA trust store before any network access
RUN dnf upgrade -y ca-certificates \
    && update-ca-trust extract

# Install SSH, and other utilities
RUN set -ex \
    && dnf install -y openssh-clients \
    && mkdir ~/.ssh \
    && mkdir -p /opt/tools \
    && mkdir -p /codebuild/image/config \
    && touch ~/.ssh/known_hosts \
    && ssh-keyscan -t rsa,ed25519,ecdsa -H github.com >> ~/.ssh/known_hosts \
    && ssh-keyscan -t rsa,ed25519,ecdsa -H bitbucket.org >> ~/.ssh/known_hosts \
    && chmod 600 ~/.ssh/known_hosts \
    && dnf install -y make gcc gettext \
    && dnf install -y \
           ImageMagick asciidoc bzip2-devel \
           docbook-dtds docbook-style-xsl e2fsprogs expat-devel expect fakeroot \
           glib2-devel groff gzip icu iptables jq krb5-server libargon2-devel \
           libcurl-devel libdb-devel libedit-devel libevent-devel libffi-devel \
           libicu-devel libjpeg-devel libpng-devel libserf sqlite-devel \
           libtidy-devel libunwind libwebp-devel libxml2-devel libxslt libxslt-devel \
           libyaml-devel libzip-devel mariadb105-devel mlocate \
           ncurses-devel oniguruma-devel openssl openssl-devel perl-DBD-SQLite \
           perl-DBI perl-HTTP-Date perl-TimeDate perl-YAML-LibYAML \
           postgresql-devel procps-ng python-configobj readline-devel rsync sgml-common \
           tar tcl tk vim wget which xfsprogs xmlto xorg-x11-server-Xvfb xz-devel \
           amazon-ecr-credential-helper git-lfs runc acl unzip \
           automake binutils bison brotli file findutils flex libsecret-devel libtool \
           libxkbfile-devel lz4 m4 mesa-libgbm-devel net-tools pigz pkg-config xorriso xz zip

RUN /usr/sbin/useradd codebuild-user

ENV HOME="/tmp"
ENV LAMBDA_USER_HOME="/tmp/opt"
#=======================End of layer: core  =================

FROM core AS tools

# Install Git
RUN set -ex \
   && GIT_VERSION=2.56.1 \
   && GIT_SHA256=f0b0bf89264b9bd2e1c640363e7529643989da76281600473c50745cd34a607f \
   && GIT_TAR_FILE=git-$GIT_VERSION.tar.xz \
   && GIT_SRC=https://cdn.kernel.org/pub/software/scm/git/$GIT_TAR_FILE \
   && curl -fsSL -o $GIT_TAR_FILE $GIT_SRC \
   && echo "$GIT_SHA256  $GIT_TAR_FILE" | sha256sum -c - \
   && tar xJf $GIT_TAR_FILE \
   && cd git-$GIT_VERSION \
   && make -j$(nproc) prefix=/usr NO_RUST=1 \
   && make install prefix=/usr NO_RUST=1 \
   && cd .. && rm -rf git-$GIT_VERSION \
   && rm -rf $GIT_TAR_FILE /tmp/* \
   && git --version

# Install AWS CLI v2
# https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2-linux.html
RUN curl -fsSL https://awscli.amazonaws.com/awscli-exe-linux-aarch64.zip -o /tmp/awscliv2.zip \
    && unzip -q /tmp/awscliv2.zip -d /opt \
    && /opt/aws/install --update -i /usr/local/aws-cli -b /usr/local/bin \
    && rm /tmp/awscliv2.zip \
    && rm -rf /opt/aws \
    && aws --version

# Install AWS SAM CLI
# https://github.com/aws/aws-sam-cli/releases
RUN SAM_VERSION=1.174.1 \
    && curl -fsSL -o /tmp/samcli.zip https://github.com/aws/aws-sam-cli/releases/download/v${SAM_VERSION}/aws-sam-cli-linux-arm64.zip \
    && unzip -q /tmp/samcli.zip -d /opt \
    && /opt/install --update -i /usr/local/sam-cli -b /usr/local/bin \
    && rm /tmp/samcli.zip /opt/install \
    && rm -rf /opt/aws-sam-cli-src \
    && sam --version

# AWS Tools
# https://docs.aws.amazon.com/eks/latest/userguide/install-kubectl.html https://github.com/eksctl-io/eksctl/releases
# https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ECS_CLI_installation.html
RUN set -ex \
    && EKS_BIN_URL=https://s3.us-west-2.amazonaws.com/amazon-eks/1.36.2/2026-07-05/bin/linux/arm64 \
    && EKSCTL_VERSION=0.233.0 \
    && ECS_CLI_VERSION=v1.21.0 \
    && ECS_CLI_SHA256=83c1c15b9dc00a24858cf3e1cac3c90fa30a6ef5f6e72787b8a07e476e2c1584 \
    && cd /usr/local/bin \
    && for bin in kubectl aws-iam-authenticator; do \
           curl -fsSLO $EKS_BIN_URL/$bin \
           && curl -fsSL $EKS_BIN_URL/$bin.sha256 | sha256sum -c - || exit 1 ; \
       done \
    && curl -fsSL -o /tmp/eksctl_Linux_arm64.tar.gz https://github.com/eksctl-io/eksctl/releases/download/v${EKSCTL_VERSION}/eksctl_Linux_arm64.tar.gz \
    && curl -fsSL https://github.com/eksctl-io/eksctl/releases/download/v${EKSCTL_VERSION}/eksctl_checksums.txt \
           | grep " eksctl_Linux_arm64.tar.gz$" | (cd /tmp && sha256sum -c -) \
    && tar xzf /tmp/eksctl_Linux_arm64.tar.gz -C /usr/local/bin \
    && rm /tmp/eksctl_Linux_arm64.tar.gz \
    && curl -fsSL -o /usr/local/bin/ecs-cli https://s3.amazonaws.com/amazon-ecs-cli/ecs-cli-linux-arm64-${ECS_CLI_VERSION} \
    && echo "$ECS_CLI_SHA256  /usr/local/bin/ecs-cli" | sha256sum -c - \
    && chmod +x /usr/local/bin/kubectl /usr/local/bin/aws-iam-authenticator /usr/local/bin/eksctl /usr/local/bin/ecs-cli \
    && kubectl version --client \
    && eksctl version \
    && ecs-cli --version
#=======================  End of layer: tools  =================

FROM tools AS dotnet_runtime

# https://builds.dotnet.microsoft.com/dotnet/release-metadata/8.0/releases.json
ENV DOTNET_SDK_VERSION="8.0.425"
ENV DOTNET_VERSION="8.0.31"
ENV DOTNET_SDK_DOWNLOAD_URL="https://builds.dotnet.microsoft.com/dotnet/Sdk/$DOTNET_SDK_VERSION/dotnet-sdk-$DOTNET_SDK_VERSION-linux-arm64.tar.gz"
ENV DOTNET_SDK_DOWNLOAD_SHA512="84a4d017d74d7aa842e981679d1b044e6be1f35b9b2b214021e30bc40871d016d29611cca373d8502ad5c890e3ad360ee698f9cf2d7a4d5a9fba102d88ba310f"
ENV DOTNET_DIR="/var/lang/bin"

RUN set -ex \
    && curl -fsSL $DOTNET_SDK_DOWNLOAD_URL -o dotnet.tar.gz \
    && echo "$DOTNET_SDK_DOWNLOAD_SHA512  dotnet.tar.gz" | sha512sum -c - \
    && tar -zxf dotnet.tar.gz -C $DOTNET_DIR \
    && rm dotnet.tar.gz \
    && for fw in Microsoft.NETCore.App Microsoft.AspNetCore.App; do \
           test -d $DOTNET_DIR/shared/$fw/$DOTNET_VERSION || exit 1 ; \
           find $DOTNET_DIR/shared/$fw -mindepth 1 -maxdepth 1 -type d ! -name $DOTNET_VERSION -exec rm -rf {} + ; \
       done \
    && dotnet --list-runtimes \
    && test "$(dotnet --list-runtimes | grep -c -v " $DOTNET_VERSION ")" = 0

# Add .NET Core Global Tools install folder to PATH
ENV DOTNET_CLI_HOME=$LAMBDA_USER_HOME \
    PATH="$LAMBDA_USER_HOME/.dotnet/tools:$PATH"

# Trigger the population of the local package cache
ENV NUGET_XMLDOC_MODE="skip"
ENV DOTNET_SYSTEM_GLOBALIZATION_INVARIANT="true"
RUN set -ex \
    && mkdir warmup \
    && cd warmup \
    && dotnet new \
    && cd .. \
    && rm -rf warmup \
    && rm -rf /tmp/NuGetScratch

# Install Powershell Core
# https://learn.microsoft.com/powershell/scripting/install/install-other-linux https://github.com/PowerShell/PowerShell/releases
ENV POWERSHELL_VERSION="7.6.10"
ENV POWERSHELL_DOWNLOAD_URL="https://github.com/PowerShell/PowerShell/releases/download/v$POWERSHELL_VERSION/powershell-$POWERSHELL_VERSION-linux-arm64.tar.gz"
ENV POWERSHELL_DOWNLOAD_SHA="439432cdecf4418413b9a8f547e3ab4d9b40e8e4258913ec3d15fc92c67a9235"

RUN set -ex \
    && curl -fsSL $POWERSHELL_DOWNLOAD_URL -o powershell.tar.gz \
    && echo "$POWERSHELL_DOWNLOAD_SHA  powershell.tar.gz" | sha256sum -c - \
    && mkdir -p /opt/microsoft/powershell/$POWERSHELL_VERSION \
    && tar zxf powershell.tar.gz -C /opt/microsoft/powershell/$POWERSHELL_VERSION \
    && rm powershell.tar.gz \
    && chmod +x /opt/microsoft/powershell/$POWERSHELL_VERSION/pwsh \
    && ln -s /opt/microsoft/powershell/$POWERSHELL_VERSION/pwsh /usr/bin/pwsh \
    && pwsh --version
#=======================End of layer: dotnet_runtime  =================

FROM dotnet_runtime AS al_v1

COPY legal/bill_of_material.txt /usr/share/doc/bill_of_material.txt

# Cleanup
RUN rm -fr /tmp/*
#=======================End of layer: al_lambda_v1  =================
