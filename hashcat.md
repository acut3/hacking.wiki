Crack md5 hashes of email addresses:

```sh
python -c '[print("?l?d,?l?d.,?1" + "?2"*length + suffix) for length in range(10) for suffix in ["@gmail.com", "@yahoo.com", "@hotmail.com"]]' > hashcat_mask
hashcat -O -a 3 -m 0 hashcat_hashes.txt hashcat_mask.txt
```