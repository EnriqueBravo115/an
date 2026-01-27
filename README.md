```sh
docker build -t arch-ansible .
docker run -it arch-ansible
```

```sh
SOURCE_KEY="./.ssh/id_rsa"
DEST_KEY="$HOME/.ssh/id_rsa"
SSH_DIR="$(dirname "$DEST_KEY")"
AUTHORIZED_KEYS="$SSH_DIR/authorized_keys"

mkdir -p "$SSH_DIR"
chmod 700 "$SSH_DIR"

cp "$SOURCE_KEY" "$DEST_KEY"
chmod 600 "$DEST_KEY"

cp "$SOURCE_KEY.pub" "$DEST_KEY.pub"
chmod 644 "$DEST_KEY.pub"

touch "$AUTHORIZED_KEYS"
chmod 600 "$AUTHORIZED_KEYS"

grep -qxF "$(cat "$DEST_KEY.pub")" "$AUTHORIZED_KEYS" || \
  cat "$DEST_KEY.pub" >> "$AUTHORIZED_KEYS"

eval "$(ssh-agent -s)"
ssh-add "$DEST_KEY"
```
