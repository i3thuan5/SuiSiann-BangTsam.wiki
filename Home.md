### 算總時數指令
```
find .  -name '*.wav' -exec sox -t wav {}  -n stat  \; 2>&1 \ 
  | grep Length \
  | sed -n 's#^Length (seconds):[^0-9]*\([0-9.]*\)$#\1#p' \
  | paste -sd+ \
  | bc
```
