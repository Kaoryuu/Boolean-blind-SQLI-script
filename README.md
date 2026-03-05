Boolean Blind SQLi Extractor (MSSQL)

A manual Boolean-Based Blind SQL injection script targeting Microsoft SQL Server, developed during a HackTheBox machine exploitation where SQLMap was ineffective due to WAF filtering.

> [!WARNING]
> This tool is intended for educational purposes and authorized penetration testing only.
> Do not use against systems you don't have explicit permission to test.

## Features
- Automatic vulnerability detection
- Supports GET and POST methods
- Enumerates databases, tables, columns and data
- MSSQL-specific payloads
- WAF bypass with optimized charsets
- Case-sensitive extraction using COLLATE Latin1_General_CS_AS

## Usage
```bash
# Check if parameter is vulnerable + dump databases
python3 script.py --url  --param  --method  --dump database

# Dump tables from a database
python3 script.py --url  --param  --method  --dump tables --database 

# Dump all data from a table
python3 script.py --url  --param  --method  --dump data --database  --table 
```

## Example (HackTheBox - Streamio)
```bash
python3 script.py --url https://watch.streamio.htb/search.php --param q --method POST --dump data --database streamio --table users
```

## Requirements
```bash
pip install requests
```

## Disclaimer
This tool was created for the HackTheBox platform in a controlled environment.
The author is not responsible for any misuse.
