```zsh
PLUTO_PORT=2345; julia -e "import Pluto; Pluto.run(port=$PLUTO_PORT, require_secret_for_access=false, require_secret_for_open_links=false, launch_browser=false)"
```

```zsh
~/.julia/dev/Pluto/test/frontend$ PLUTO_PORT=2345 npm run test
                                  PLUTO_PORT=2345 npm run test -- -t=PlutoAutocomplete
```