ARG MOLECULE_DISTRO=docker.io/library/debian:stable
FROM ${MOLECULE_DISTRO}

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
      python3 \
      systemd \
      systemd-sysv \
      dbus \
      ca-certificates \
      dnsutils && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/* && \
    # Ubuntu's systemd package pulls in and enables systemd-resolved, whose
    # stub listener binds :53 (127.0.0.53) before the role ever runs. Linux
    # won't let CoreDNS's wildcard `:53` bind coexist with that specific-
    # address bind, so CoreDNS crash-loops until systemd gives up and marks
    # it failed — real target hosts don't have this resolver, so it's masked
    # here rather than in the role itself. Symlinking to /dev/null masks it
    # the same way `systemctl mask` would, without needing a running systemd
    # during the image build.
    ln -sf /dev/null /etc/systemd/system/systemd-resolved.service

CMD ["/usr/sbin/init"]
