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

FROM public.ecr.aws/lambda/java:11-x86_64 AS core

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

FROM tools AS java_runtime

ENV MAVEN_HOME="/opt/maven" \
    MAVEN_VERSION=3.9.16 \
    GRADLE_VERSION=8.14.8 \
    ANT_VERSION=1.10.18 \
    MAVEN_DOWNLOAD_SHA512="831a8591fe20c8243b1dbe7d71e3244f31d1665b0804b2e825e38cbbe5ce0cafb8338851f90780735568773e0a6cd07bbec107cda0b896b008b861075358b6f6" \
    GRADLE_DOWNLOADS_SHA256="34b008b7b744e4d12468e97ba03c572d0cd786fd0334e61e0171ea3d1a566b73" \
    ANT_DOWNLOAD_SHA512="c510d744876d8da48dabc9495b023b6ec5284a0f18b40ee50d98ce099e791ca5c73e3cd4c80d3c90d3efc03f9620be43aad0a373ed47198284f7e3373e0db2c3"

ARG MAVEN_CONFIG_HOME="/root/.m2"

# Install Maven
# https://archive.apache.org/dist/maven/maven-3/
RUN set -ex \
    && mkdir -p $MAVEN_HOME \
    && curl -fsSL -o /var/tmp/apache-maven-$MAVEN_VERSION-bin.tar.gz https://archive.apache.org/dist/maven/maven-3/$MAVEN_VERSION/binaries/apache-maven-$MAVEN_VERSION-bin.tar.gz \
    && echo "$MAVEN_DOWNLOAD_SHA512  /var/tmp/apache-maven-$MAVEN_VERSION-bin.tar.gz" | sha512sum -c - \
    && tar xzf /var/tmp/apache-maven-$MAVEN_VERSION-bin.tar.gz -C $MAVEN_HOME --strip-components=1 \
    && rm /var/tmp/apache-maven-$MAVEN_VERSION-bin.tar.gz \
    && /usr/sbin/update-alternatives --install /usr/bin/mvn mvn /opt/maven/bin/mvn 10000 \
    && mkdir -p $MAVEN_CONFIG_HOME \
    && mvn --version \
    # Install Gradle
    # https://services.gradle.org/distributions/
    && curl -fsSL -o /tmp/gradle.zip https://services.gradle.org/distributions/gradle-$GRADLE_VERSION-all.zip \
    && echo "$GRADLE_DOWNLOADS_SHA256  /tmp/gradle.zip" | sha256sum -c - \
    && unzip -q /tmp/gradle.zip -d /usr/local \
    && rm /tmp/gradle.zip \
    && ln -s /usr/local/gradle-$GRADLE_VERSION/bin/gradle /usr/bin/gradle \
    # Install Ant
    # https://archive.apache.org/dist/ant/binaries/
    && curl -fsSL -o /var/tmp/apache-ant-$ANT_VERSION-bin.tar.gz https://archive.apache.org/dist/ant/binaries/apache-ant-$ANT_VERSION-bin.tar.gz \
    && echo "$ANT_DOWNLOAD_SHA512  /var/tmp/apache-ant-$ANT_VERSION-bin.tar.gz" | sha512sum -c - \
    && tar xzf /var/tmp/apache-ant-$ANT_VERSION-bin.tar.gz -C /opt \
    && rm /var/tmp/apache-ant-$ANT_VERSION-bin.tar.gz \
    && /usr/sbin/update-alternatives --install /usr/bin/ant ant /opt/apache-ant-$ANT_VERSION/bin/ant 10000 \
    && ant -version

COPY tools/runtime_configs/maven/settings.xml $MAVEN_HOME/conf/settings.xml

ENV GRADLE_USER_HOME $LAMBDA_USER_HOME/.gradle
#=======================End of layer: java_runtime  =================

FROM java_runtime AS al_v1

COPY legal/bill_of_material.txt /usr/share/doc/bill_of_material.txt

# Cleanup
RUN rm -fr /tmp/*
#=======================End of layer: al_lambda_v1  =================
