# Release notes

## 1.0.0-beta.6

**New**
- Remove one host, several hosts or a whole deployment from **Deployments**. Tether stops new sign-ins, removes the host pool registration, the Azure Arc machine and the Active Directory computer, then deletes the VM. **Remove** replaces **Archive**.
- Each deployment lists its hosts, with their status, who they are assigned to and who is signed in.
- A host pool can be removed with its deployment if Tether created it and nothing else uses it.
- Tether warns you when you give a desktop to a person who exists only in Entra ID. They can't sign in to domain-joined hosts. Members of a group are not checked.

**Fixed**
- The arrow beside **Images** covered its label in the sidebar.

**Known limits**
- **Proxmox VE is the platform tested end to end for this beta:** building an image, creating a host pool, deploying hosts, signing in and removing a host. Hyper-V and vSphere have not been through that full test on this release.
- Two kinds of removal have been tested only against simulated systems: removing a host while someone is signed in, and removing a deployment together with its host pool. Try them on something you can afford to lose first.
- After a host is removed, its Entra ID device record stays until your next AD Connect sync (every 30 minutes by default). Wait for that before you deploy another host with the same name.
