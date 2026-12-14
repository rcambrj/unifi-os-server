# UniFi OS Server for NixOS

Run UniFi OS Server on NixOS with Podman.

* Weekly updates

> Current state: unstable

## Usage

```nix
{
  inputs.unifi-os-server.url = "github:rcambrj/unifi-os-server";

  outputs = { nixpkgs, unifi-os-server, ... }: {
    nixosConfigurations.host = let
      system = "x86_64-linux"; # or aarch64-linux, x86_64-darwin, aarch64-darwin
    in nixpkgs.lib.nixosSystem {
      inherit system;

      # install the package (darwin)
      environment.systemPackages = unifi-os-server.packages.${system}.unifi-os-server;

      # or configure the service (linux)
      modules = [
        unifi-os-server.nixosModules.unifi-os-server
        {
          virtualisation.podman.enable = true;
          virtualisation.oci-containers.backend = "podman";

          services.unifi-os-server = {
            enable = true;
            uosSystemIP = "192.168.1.10";
            openFirewallUiPort = true;
            openFirewallServicePorts = true;
          };
        }
      ];
    };
  };
}
```

`uosSystemIP` defaults to `127.0.0.1`. Set it to the IP address UniFi devices can reach
for this UniFi OS Server. This is the inform IP address used in adoption URLs such as
`http://192.168.1.10:8080/inform`.

## Migrating from 5.0 to 6.0

In-place migration is not supported. Use a UniFi OS backup to restore into a fresh
state directory. If you set `services.unifi-os-server.stateDir`, substitute your
configured path for `/var/lib/unifi-os-server` below.

1. Download a backup from the UniFi OS 5.x web UI (Settings => Control Plane => Backups => Download Backup).
2. Stop the old service: `systemctl stop podman-unifi-os-server.service`.
3. Move the old state aside:
   `mv /var/lib/unifi-os-server /var/lib/unifi-os-server.bak`.
4. From your NixOS configuration flake, run `nix flake update unifi-os-server`.
5. Recreate the empty state directories before switching, since a rebuild may not
   reapply unchanged tmpfiles rules:

   ```sh
   systemd-tmpfiles --create --prefix=/var/lib/unifi-os-server
   nixos-rebuild switch --flake .#host
   ```

6. Open the 6.x web UI and restore the backup (Settings => Control Plane => Backups => Restore from Backup).

## Credits

* Inspired by [this thread on discourse](https://discourse.nixos.org/t/unifi-os-server-on-nixos/76039)
* Which in turn references [a unihosted.com blog post](https://www.unihosted.com/blog/running-unifi-os-server-in-docker)
* Not affiliated with UniFi
