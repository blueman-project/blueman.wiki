blueman __2.1__ will require the user to authenticate as root to use some of it's features. To manage this blueman uses PolicyKit for this. Most Gnu+Linux distributors will want to create a PolicyKit rule to avoid their users having to enter the root password over and over. Below is an example rules file which on most distribution will need to be placed in ``/etc/polkit-1/rules.d/``. Some distribution may not use the ``wheel`` group so make sure to replace that with whatever is appropriate.

````
/* Allow users in wheel group to use blueman feature requiring root without authentication */
polkit.addRule(function(action, subject) {
    if ((action.id == "org.blueman.network.setup" ||
         action.id == "org.blueman.dhcp.client" ||
         action.id == "org.blueman.rfkill.setstate" ||
         action.id == "org.blueman.pppd.pppconnect") &&
        subject.isInGroup("wheel")) {
        return polkit.Result.YES;
    }
});
````