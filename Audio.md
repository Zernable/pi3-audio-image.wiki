### Control volume remotely 
1. Create new user, add to audio group and set custom login shell

`adduser --ingroup audio --shell /opt/set_mixer_vol.sh mixer`

2. Configure ssh to allow passwordless login for new "mixer" user from node-red