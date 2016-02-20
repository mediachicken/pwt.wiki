pwg can generate complex passwords of virtually any length. 


## Todo:
- Add the ability to exclude symbols

    This needs to be done as not all web site accept symbols in passwords. Maybe this could be done with a flag like `-s|--simple`?

- Allow a pattern to be included in the arguments that gives instructions on how to generate passwords.

    - This would allow for anybody to create a rule for generation that fits the constrains of a specific website's password field.  
    - An example of this would be the pattern defined in the pwg script: `_$%*\&A-Z-a-z-0-9`. This basically needs to just be exposed to the user. :warning: Will need to sink some serious consideration to sanitization though when allowing custom filters. The last thing we would want is somebody sharing a custom filter in the community that performs malicious actions.

## Reference
     usage : pwg <optional:length|default=16>