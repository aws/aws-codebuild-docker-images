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

FROM public.ecr.aws/lambda/python:3.11-x86_64 AS core

# Refresh the CA trust store before any network access
RUN yum update -y ca-certificates \
    && update-ca-trust extract

# Install SSH, and other utilities
RUN set -ex \
    && yum install -y -q openssh-clients \
    && mkdir ~/.ssh \
    && mkdir -p /opt/tools \
    && mkdir -p /codebuild/image/config \
    && touch ~/.ssh/known_hosts \
    && ssh-keyscan -t rsa,ed25519,ecdsa -H github.com >> ~/.ssh/known_hosts \
    && ssh-keyscan -t rsa,ed25519,ecdsa -H bitbucket.org >> ~/.ssh/known_hosts \
    && chmod 600 ~/.ssh/known_hosts \
    && yum groupinstall -y -q "Development tools" \
    && OPENSSL_PKGS="openssl openssl-devel" \
    && if rpm -q openssl-snapsafe-libs >/dev/null; then \
           OPENSSL_VR=$(rpm -q --qf '%{VERSION}-%{RELEASE}' openssl-snapsafe-libs) \
           && OPENSSL_PKGS="openssl-$OPENSSL_VR openssl-devel-$OPENSSL_VR"; \
       fi \
    && yum install -y -q \
           ImageMagick asciidoc bzip2-devel \
           docbook-dtds docbook-style-xsl e2fsprogs expat-devel expect fakeroot \
           glib2-devel groff gzip icu iptables jq krb5-server libargon2-devel \
           libcurl-devel libdb-devel libedit-devel libevent-devel libffi-devel \
           libicu-devel libjpeg-devel libpng-devel libserf sqlite-devel \
           libtidy-devel libunwind libwebp-devel libxml2-devel libxslt libxslt-devel \
           libyaml-devel libzip-devel mariadb105-devel mlocate \
           ncurses-devel oniguruma-devel $OPENSSL_PKGS perl-DBD-SQLite \
           perl-DBI perl-HTTP-Date perl-TimeDate perl-YAML-LibYAML \
           postgresql-devel procps-ng python-configobj readline-devel rsync sgml-common \
           tar tcl tk vim wget which xfsprogs xmlto xorg-x11-server-Xvfb xz-devel \
           amazon-ecr-credential-helper unzip xz \
           net-tools pigz libsecret-devel libxkbfile-devel mesa-libgbm-devel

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
   && make -j$(nproc) prefix=/usr NO_RUST=1 NO_OPENSSL=1 \
   && make install prefix=/usr NO_RUST=1 NO_OPENSSL=1 \
   && cd .. && rm -rf git-$GIT_VERSION \
   && rm -rf $GIT_TAR_FILE /tmp/* \
   && git --version

# Install Git LFS
# https://github.com/git-lfs/git-lfs/releases
RUN set -ex \
    && GIT_LFS_VERSION=3.8.1 \
    && GIT_LFS_TAR_FILE=git-lfs-linux-amd64-v$GIT_LFS_VERSION.tar.gz \
    && GIT_LFS_URL=https://github.com/git-lfs/git-lfs/releases/download/v$GIT_LFS_VERSION \
    && curl -fsSL -o /tmp/$GIT_LFS_TAR_FILE $GIT_LFS_URL/$GIT_LFS_TAR_FILE \
    && curl -fsSL $GIT_LFS_URL/sha256sums.asc \
           | grep " \*$GIT_LFS_TAR_FILE$" | (cd /tmp && sha256sum -c -) \
    && tar xzf /tmp/$GIT_LFS_TAR_FILE -C /tmp \
    && install -m 0755 /tmp/git-lfs-$GIT_LFS_VERSION/git-lfs /usr/bin/git-lfs \
    && rm -rf /tmp/$GIT_LFS_TAR_FILE /tmp/git-lfs-$GIT_LFS_VERSION \
    && git lfs install --system --skip-repo \
    && git lfs version

# Install AWS CLI v2
# https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2-linux.html
RUN curl -fsSL https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip -o /tmp/awscliv2.zip \
    && unzip -q /tmp/awscliv2.zip -d /opt \
    && /opt/aws/install --update -i /usr/local/aws-cli -b /usr/local/bin \
    && rm /tmp/awscliv2.zip \
    && rm -rf /opt/aws \
    && aws --version

# Install AWS SAM CLI
# https://github.com/aws/aws-sam-cli/releases
RUN SAM_VERSION=1.174.1 \
    && curl -fsSL -o /tmp/samcli.zip https://github.com/aws/aws-sam-cli/releases/download/v${SAM_VERSION}/aws-sam-cli-linux-x86_64.zip \
    && unzip -q /tmp/samcli.zip -d /opt \
    && /opt/install --update -i /usr/local/sam-cli -b /usr/local/bin \
    && rm /tmp/samcli.zip /opt/install \
    && rm -rf /opt/aws-sam-cli-src \
    && sam --version

# AWS Tools
# https://docs.aws.amazon.com/eks/latest/userguide/install-kubectl.html https://github.com/eksctl-io/eksctl/releases
# https://docs.aws.amazon.com/AmazonECS/latest/developerguide/ECS_CLI_installation.html
RUN set -ex \
    && EKS_BIN_URL=https://s3.us-west-2.amazonaws.com/amazon-eks/1.36.2/2026-07-05/bin/linux/amd64 \
    && EKSCTL_VERSION=0.233.0 \
    && ECS_CLI_VERSION=v1.21.0 \
    && ECS_CLI_SHA256=b041f0862ad4d84630b4145e82222f378cabed52ad9b2edeeb1c798193a4b98d \
    && cd /usr/local/bin \
    && for bin in kubectl aws-iam-authenticator; do \
           curl -fsSLO $EKS_BIN_URL/$bin \
           && curl -fsSL $EKS_BIN_URL/$bin.sha256 | sha256sum -c - || exit 1 ; \
       done \
    && curl -fsSL -o /tmp/eksctl_Linux_amd64.tar.gz https://github.com/eksctl-io/eksctl/releases/download/v${EKSCTL_VERSION}/eksctl_Linux_amd64.tar.gz \
    && curl -fsSL https://github.com/eksctl-io/eksctl/releases/download/v${EKSCTL_VERSION}/eksctl_checksums.txt \
           | grep " eksctl_Linux_amd64.tar.gz$" | (cd /tmp && sha256sum -c -) \
    && tar xzf /tmp/eksctl_Linux_amd64.tar.gz -C /usr/local/bin \
    && rm /tmp/eksctl_Linux_amd64.tar.gz \
    && curl -fsSL -o /usr/local/bin/ecs-cli https://s3.amazonaws.com/amazon-ecs-cli/ecs-cli-linux-amd64-${ECS_CLI_VERSION} \
    && echo "$ECS_CLI_SHA256  /usr/local/bin/ecs-cli" | sha256sum -c - \
    && chmod +x /usr/local/bin/kubectl /usr/local/bin/aws-iam-authenticator /usr/local/bin/eksctl /usr/local/bin/ecs-cli \
    && kubectl version --client \
    && eksctl version \
    && ecs-cli --version
#=======================  End of layer: tools  =================

FROM tools AS python_runtime

ENV PYYAML_VERSION="6.0.4" \
    PATH="/usr/local/bin:$PATH" \
    LC_ALL=C.UTF-8 \
    LANG=C.UTF-8

RUN pip3 install --no-cache-dir wheel \
    && pip3 install --no-cache-dir "PyYAML==$PYYAML_VERSION" \
    && pip3 install --no-cache-dir pipenv virtualenv \
    && pip3 install --no-cache-dir --upgrade setuptools boto3 \
    && rm -fr /var/tmp/*

COPY tools/runtime_configs/pip/pip.conf /etc/pip.conf

ENV PYTHONPATH="$LAMBDA_USER_HOME/python/site-packages"
ENV PATH="/root/.local/bin:$PYTHONPATH/bin:$PATH"

#=======================End of layer: python_runtime  =================

FROM python_runtime AS al_v1

COPY legal/bill_of_material.txt /usr/share/doc/bill_of_material.txt

# Cleanup
RUN rm -fr /tmp/*
#=======================End of layer: al_lambda_v1  =================
