vyos configuration (vyos2 used as example but config is the same on vyos1 with different addresses)

ethernet eth0 {

     address 10.0.17.59/24

     vrrp {

          vrrp-group 159 {

               advertise-interval 1

               preempt true

               sync-group wansync-group9

               virtual-address 10.0.17.79

               }

       }

}


ethernet eth1 {

      address 10.0.5.3/24

      vrrp {

          vrrp-group 10 {

               sync-group wansync-group9

               virtual-address 10.0.5.1

               }

        }

}

nat rules, portforwards for 80 and 22

destination {

    rule 10 {

          destination {

               port 80

    }

    inbound-interface eth0

    protocol tcp

    translation {

          address 10.0.5.110 (web02 addr)

           }

     }

     rule 15 {

     destination {

          port 22

     }

     inbound-interface eth0

     protocol tcp

     translation {

           address 10.0.5.110

     }

   }

}

nat source rule from LAN to WAN

source {

     rule 10 {

           outbound-interface eth0

           source {

                address 10.0.5.0/24

           }

           translation {

                 address masquerade

           }

      }

}



web02-configuration(web01 had problems getting ip, might need new box)

ipv4 address: 10.0.5.110 gateway: 10.0.5.1 hostname: web02-rob

httpd installed and test index.html file in /var/www/html

firewalld disabled to allow traffic on port 80 and 22

root access not disabled for ssh since I was having issues getting google auth to work with non-root accounts

**yum install google-authenticator** and then run: **google-authenticator** to setup

/etc/ssh/sshd_config for MFA: **ChallengeResponseAuthentication yes** uncommented

/etc/pam.d/sshd for MFA: **auth required pam_google_authenticator.so** added to config

