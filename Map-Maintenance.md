Notes for map admins for map maintenance:

***Clone all maps:***
```
export OAUTH_TOKEN=............
for i in $(seq 1 6); do
  for map in $(
    curl -s -H "Authorization: token ${OAUTH_TOKEN}" \
        "https://api.github.com/orgs/triplea-maps/repos?page=$i&size=100" \
      | grep "ssh_url" \
      | sed 's|^.*: "\(.*\)",$|\1|' \
  ); do
    git clone $map
  done
done
```