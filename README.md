# wafem

Dotenv file validator: wafem compares your `.env` with the example file and with the code that reads variables, then lists what is missing, unused or suspicious.

## The usual morning

You pull, start the service and it dies with a complaint about an undefined connection string. A teammate added a variable on their machine and in their own `.env`, and the example file never heard about it. wafem catches that at pull time.

## Running it

```sh
wafem
```

```
missing    REDIS_URL          read in worker/queue.py:12, absent from .env
undocument SENTRY_DSN         in .env, not in .env.example
unused     LEGACY_API_HOST    in both files, never read
shape      PORT               "8080 " has trailing space
secret     .env.example       STRIPE_KEY looks like a live credential
```

The last line deserves attention. Example files are committed, so a real key pasted there is public to everyone with access to the history.

## Finding the reads

It recognises `os.environ[...]`, `os.getenv`, `process.env.X`, `ENV['X']` and `os.Getenv`. Names assembled dynamically cannot be resolved, so declare them in `wafem.toml` under `dynamic`.

## Typed expectations

Add hints as comments in the example file:

```
PORT=8080            # int 1..65535
DEBUG=false          # bool
LOG_LEVEL=info       # one of debug,info,warn
DATABASE_URL=        # url required
```

Values in your real file are checked against these. Error messages name the variable and the rule but never echo the value, so output is safe to paste into chat.

## Parsing differences

Shells, Docker Compose and the popular libraries disagree about quotes, `export` prefixes, inline `#` characters and `$VAR` expansion. `--dialect compose` checks your file the way that loader would read it, and `wafem explain KEY` shows the value each dialect would produce, masked except for length and whitespace.

## Install

```sh
pip install ./wafem
```

Python 3.9 upward, no other packages.

## Useful options

| Option | Effect |
|---|---|
| `--file .env.ci` | check a different environment |
| `--only missing` | restrict the categories |
| `--write-example` | add absent names to the example with empty values |
| `--strict` | treat unused entries as errors |

## Exit codes

0 all consistent, 1 problems found, 2 a file could not be parsed.

## Out of bounds

wafem does not load variables into your process, encrypt anything or fetch from a secret manager. It reads text files and source code on disk. Its credential detection is pattern based and will miss a password that looks like an ordinary word, so treat a clean result as a small reassurance and nothing more.

## Sharing safely

`wafem redact .env` writes a copy with every value replaced by a placeholder of the same type, which is handy when asking for help. Comments and ordering survive, so a colleague can see how your file is arranged without seeing what is in it. Review the result before sending it anyway, since someone may have written a password inside a comment and no parser can know that.
