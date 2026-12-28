# OpenWrt NSS

This started out as a private repo for building a variant of the work by [Qosmio](https://github.com/qosmio/openwrt-ipq) refining NSS usability on various Qualcomm platforms.
However, more recently, the focus has turned to the work being done by [JuliusBairaktaris](https://github.com/JuliusBairaktaris/openwrt-ppe-nss) in the same area in the absence of Qosmio.

The workflow builds the `ppe-nss` branch with PPE wired offload and the
new NSS Wi-Fi driver. Existing PPE installations should upgrade with
**Keep settings** enabled to preserve their NSS Wi-Fi, firewall and SQM
configuration.

The EDMA-to-PPE migration hook has been retired. Fresh installations and
factory resets require configuration of NSS firmware **11.4** for 802.11s
mesh, hardware flow offloading, and `hw_ppe.qos` for hardware SQM where used.

I personally only have an interest in two targets on the ipq807x platform, and have added a few custom packages as well. If you happen to be building for the Linksys MX4200 v1 and v2, then all you need to do is adjust the R2 output stuff and add secrets for the Discord related things too as it'll fail without the correct changes! 😅

Feel free to fork the repo (or just outright copy it, I don't care!) if the work in here is of use to you ❤️\
As `Dropbear` is omitted in favour of `OpenSSH` and password authentication is also disabled by the included `sshd_config`, you'll need to either enable password authentication in the config or include your own SSH public key in `custom/files/root/.ssh/authorized_keys` in the repo - that way the changes are included at build time! 🙌

---
*yes I know the commits are messy, I hate public repos because they show how incompetent I am! but they also give unlimited free minutes for GH Actions* 🫣😅 *don't judge me for the commit history on this repo please!*

### Mesh VLAN startup recovery

Both profiles include a bounded netifd retry for configured implicit
`mesh0.10`, `.20`, `.30` and `.40` members of the matching `br-10` through
`br-40` bridges. A late member add can fail before the wireless parent
is usable. Carrier can then appear without another add event.

After a failed add, netifd retries at intervals of 5, 10, 20, 40 and 60
seconds, with up to 60 additional seconds waiting for the external parent.
It skips existing links and cancels on removal or bridge shutdown.
No UCI changes are required. On systems using this layout, run
`check-mesh` after STP convergence and inspect `logread -e mesh-vlan`.
Reassess this patch when upstream changes bridge member or parent handling.
Retire it once upstream recovery covers the failed-add case on both profiles.
