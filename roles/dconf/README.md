# dconf

Role to manage forced dconf options of Potos Linux Clients.

Writes the settings listed in `dconf_settings` as a keyfile to the system
dconf database `local` (`/etc/dconf/db/local.d/99-potos-enforced`) and locks
every key through `/etc/dconf/db/local.d/locks/99-potos-enforced`, so users
cannot change them. The database is rebuilt with `dconf update` when a file
changes. Settings removed from the list are removed from the client.

The database has to be listed in the dconf `user` profile. The profile
shipped by Fedora in `/etc/dconf/profile/user` lists `local`, `site` and
`distro`.

## Example Playbook

As this role is tested via Molecule one can use [that
playbook](../../extensions/molecule/dconf/converge.yml) as a starting point:

```yaml
---
- name: Converge
  hosts: all
  become: true
  gather_facts: true
  tasks:
    - name: Run the dconf role
      ansible.builtin.include_role:
        name: projectpotos.roles.dconf
```

## Role Variables

The default variables are defined in [defaults/main.yml](./defaults/main.yml):

```yaml
# Name of the system dconf database the settings are written to
dconf_db_name: local

# Name of the keyfile and of the lock file in the database
dconf_filename: 99-potos-enforced

# Settings to enforce and lock
dconf_settings:
  - path: /org/gnome/desktop/session/idle-delay
    value: uint32 295
    comment: Seconds of inactivity before the screen blanks (5 minutes)
  - path: /org/gnome/desktop/screensaver/lock-enabled
    value: true
    comment: Lock the screen when it blanks
  - path: /org/gnome/desktop/screensaver/lock-delay
    value: uint32 5
    comment: Seconds between blanking and locking (0 = lock immediately)
```

Setting `dconf_settings` replaces the default screen lock settings.

### Example

```yaml
dconf_settings:
  - path: /org/gnome/desktop/interface/color-scheme
    value: "'prefer-dark'"
    comment: Use the dark style
  - path: /org/gnome/desktop/media-handling/automount
    value: false
```

| variable | Default | Description                                                         |
|----------|---------|---------------------------------------------------------------------|
| path     |         | Full path of the dconf key, starting with `/`                       |
| value    |         | Value in GVariant text format; strings need inner single quotes     |
| comment  |         | Comment written above the setting in the keyfile                    |

Another option is to use `ansible-doc` to read the argument specification:

```sh
ansible-doc --type role projectpotos.roles.dconf
```
