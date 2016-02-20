pwg can generate complex passwords of virtually any length. 

## Sample Usage:
    $ pwg
    U8HgMo-Fdxmo6lQn
    $ pwg 32
    aazjbcplLUMQoDk*&BvzDcfvGaAGr4Ey
    $ pwg 1024
    *ez746ydDAcmQ87B0wF77joh0qj21eMQ22Qx59vbIYpwxvn50MkqJziODl0TEqfz&c3dewkxW1yWDnC$U7nNCF&-bVo54y*7zs*cY2ugntbb5BFmRM$dKp$Q0u4q&501HI_Rp39pXQNabj6v%&tI57Yi4hWpWiuYigPcBL5k*h70NDbx7wGy01GkZ8gW1Kl-yBu7gmcGpXpZksqc&HSg-keXq2BSvVMPzrMoD0ymFc&gl0pKPDPjc$1hjJT1n0WMtvZL8i0cyCecIf4FAowd-qodpofhIbb5qtibizxHpYqglk5MfchSRy%Tp1m-&IGlm0PUzu$fm1gRV0BD8mR4HsvQ%PcIVCui9Gx6_Od6h$0a6SzfagpuirnmP1jO1cCbPuq-WL8WSSjzA_BTmxuG3RsrZZJWy-eJP2T1HmON0FuG&rwtezO&peuqxN06d7Ooq1Mf8JgxUEYo0G0koBx3Nt3TXHxmgXJkiFdv3B3cStgcPB4aLD_ZFPS6*5wFvOsJYOCK*ElWvejBgY4%Pb5-s1FtHHjD0HM4Yi39rpoXZMCGx1ktotiwV7H3lf8R&JJyJncu0dJ%Ty3f&xZNMNpj2da*vfvadvDscr4ZQJM&oLj9BHDuRwGfPPJ%JE$6KcE2d%C3aq9yHZZO85nk6-9UCATLRP52QuKYf7VYR5l3UQ2%-$sRdn%_n*ebUg&%g7$9ymjNc%TpG0es7jUB9fWlTxjAb788rr73dxiwUiHbT5Uu2SnalEYdUDYDgxcPk*VD*BZSnWGgYNe$0ZLCtJgSqoJSNj%PzOJuqiFVFjr7Z-BUVB0r3H1TUgvqkslJ*CeaLgTzXkCNfTRbIoOiNCU8RR&$UJBWIXUkDF_uEWmTq0NGxQ$vyQeChGV&ZaDHnmjL4me-JDPcJ23icxEHqRTo%v%J7$3CUlOQU0oD0dck5rPBEeVtw%bwBU%IgChE6h9LFyRdX$1RjBRsoAYBjim9vCdx&*J$bInsD&1mjncJ7ZF_mQ&ZyO_gCSdvRbE20UzJ



## Todo:
- Add the ability to exclude symbols

    This needs to be done as not all web site accept symbols in passwords. Maybe this could be done with a flag like `-s|--simple`?

- Allow a pattern to be included in the arguments that gives instructions on how to generate passwords.

    - This would allow for anybody to create a rule for generation that fits the constrains of a specific website's password field.  
    - An example of this would be the pattern defined in the pwg script: `_$%*\&A-Z-a-z-0-9`. This basically needs to just be exposed to the user. :warning: Will need to sink some serious consideration to sanitization though when allowing custom filters. The last thing we would want is somebody sharing a custom filter in the community that performs malicious actions.

## Reference
     usage : pwg <optional:length|default=16>