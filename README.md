# Cendrite Social (archived)

This service is archived and no longer used.

Social stored each user's friend graph and profile data in plain form on the server: who is friends with whom,
pending and blocked requests, usernames and avatars. Anyone with access to the server or its database could read
all of it.

That data now lives in [cendrite.accountstore](https://github.com/cendrite/cendrite.accounstore) as state the
client encrypts before it leaves the device. Friendships and profiles are exchanged between clients, and the
server only holds ciphertext.
