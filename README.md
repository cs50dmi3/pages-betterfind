# pages-betterfind
Discover the internet from a different perspective. Your own search engine, your own index, your own view of the web - no more rankings or prioritisations - pure smart web crawler, fast indexing engine, and simple search platform to explore the vast and ever-growing universe of information online.

# Quick start:

# Install dependencies
python -m pip install -r requirements.txt

# Run the indexer and the crawler with 5 workers and recursive crawling; tested with 100 workers with very satisfactory results.
# The file urls.txt consists of urls - one url per line; tested with 1M+ urls.
python3 pages.py index --file urls.txt --workers 5 --recursive 

# Stop the crawler
<Ctrl+C>

# Run the search application
python bf.py


# Full Usage Guide:

## 1. Project overview

This project contains two Python scripts that work with the same SQLite
search index:

  -----------------------------------------------------------------------
  File                                Purpose
  ----------------------------------- -----------------------------------
  `pages(1).py`                       Command-line crawler and indexer.
                                      It downloads HTML pages, extracts
                                      text and links, stores them in
                                      SQLite, and provides command-line
                                      search and URL-export commands.

  `bf.py`                             Flask web interface for searching
                                      the indexed pages in a browser.
  -----------------------------------------------------------------------

The main data files are:

-   `pages.db` --- SQLite database containing the full-text search
    index, discovered links, and crawl-status information.
-   `pages_db.zip` --- compressed database archive created after an
    indexing run.
-   `url_list.txt` --- input file containing the starting URLs for a
    crawl.

Both scripts use `pages.db` and `pages_db.zip` by default. Run commands
from the project directory unless you intentionally configure paths
yourself.

## 2. Requirements and installation

Use a modern Python 3 installation with SQLite FTS5 support. The crawler
uses Python's standard-library modules for file handling, SQLite, URL
processing, concurrency, and compression. The Flask interface also uses
standard-library modules.

The external packages are:

-   `requests` --- HTTP requests.
-   `beautifulsoup4` --- HTML parsing.
-   `Flask` --- browser-based search interface.

Create and activate a virtual environment (recommended):

**macOS / Linux**

``` bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows PowerShell**

``` powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

Install the dependencies from the repository root:

``` bash
python -m pip install -r requirements.txt
```

If the repository does not contain `requirements.txt`, install the
packages directly:

``` bash
python -m pip install requests beautifulsoup4 Flask
```

The database uses SQLite FTS5. You can check whether your Python
installation supports it with:

``` bash
python -c "import sqlite3; c=sqlite3.connect(':memory:'); c.execute('CREATE VIRTUAL TABLE test USING fts5(content)'); print('SQLite FTS5 is available')"
```

If this check fails with an FTS5-related error, use a Python
distribution whose SQLite library includes FTS5.

## 3. Prepare the seed URL file

Create a text file named `url_list.txt` in the project directory. Put
one starting URL on each line:

``` text
https://example.com/
https://www.example.org/
```

Blank lines are ignored. The crawler accepts HTTP and HTTPS URLs. It can
also normalize a bare hostname such as `example.com/path` by adding
`http://`, but explicitly providing the intended scheme is recommended.

The crawler normalizes URLs before scheduling them. It removes
fragments, normalizes hostnames, and removes default HTTP/HTTPS ports.
Unsupported schemes and malformed URLs are skipped.

You can use a different input filename with the `--file` option.

## 4. Crawl and index pages

Run the crawler in `index` mode:

``` bash
python "pages(1).py" index --file url_list.txt
```

The `--file` option defaults to `url_list.txt`, so this is also valid:

``` bash
python "pages(1).py" index
```

The crawler fetches the seed URLs, extracts page text and links, and
stores the text in the SQLite FTS5 index. Only HTML/XHTML responses are
indexed; other content types are skipped.

### Recursive crawling

By default, the crawler processes the seed URLs only. To follow links
discovered on those pages, enable recursion:

``` bash
python "pages(1).py" index --file url_list.txt --recursive --max-depth 2
```

Depth is counted from the seed URLs:

-   Depth `0` --- URLs listed in `url_list.txt`.
-   Depth `1` --- links found on the seed pages.
-   Depth `2` --- links found on pages at depth 1.

The default maximum depth is `5`. The `--max-depth` option has no
practical effect unless `--recursive` is enabled.

**Important:** recursive crawling is not restricted to the seed
website's hostname. It can follow valid HTTP/HTTPS links to other
websites. The script does not implement `robots.txt` checks or a
per-host crawl-delay setting. Only crawl sites you are permitted to
access, check their crawling policies, and begin with a small seed list,
a low worker count, and a shallow depth.

### Crawler options

  -------------------------------------------------------------------------------
  Option                                            Default Description
  ---------------------------- ---------------------------- ---------------------
  `--file`                                   `url_list.txt` Text file containing
                                                            seed URLs, one per
                                                            line.

  `--workers`                                           `5` Number of parallel
                                                            HTTP workers. Must be
                                                            at least 1.

  `--recursive`                                         Off Follow links
                                                            discovered on fetched
                                                            pages.

  `--max-depth`                                         `5` Maximum recursive
                                                            depth; seed URLs are
                                                            depth 0.

  `--host-failure-threshold`                            `5` Discard a hostname
                                                            after this many
                                                            connection/request
                                                            failures.

  `--host-error-threshold`                              `5` Discard a hostname
                                                            after this many HTTP
                                                            404/410 responses.

  `--proxy-list`                                       None Optional text file
                                                            containing one proxy
                                                            URL per line.

  `--query`                                            None Search query; used in
                                                            `search` mode.

  `--export`                                           None Export search results
                                                            or discovered links
                                                            to a `.json` or
                                                            `.csv` file.
  -------------------------------------------------------------------------------

Example with a lower worker count and a shallow recursive crawl:

``` bash
python "pages(1).py" index \
  --file url_list.txt \
  --workers 2 \
  --recursive \
  --max-depth 1
```

The crawler uses a 15-second HTTP timeout and retries requests up to
five times. Temporary HTTP responses such as 403, 429, and selected
server errors are retried with increasing delays. A URL returning 404 or
410 is treated as permanently unavailable.

### Optional proxy list

If you need to route requests through proxies you are authorized to use,
create a text file such as `proxies.txt`, with one proxy URL per line:

``` text
http://127.0.0.1:8080
http://proxy.example.net:3128
```

Pass it to the crawler with:

``` bash
python "pages(1).py" index --file url_list.txt --proxy-list proxies.txt
```

A proxy is selected randomly for each request. Proxy use is optional.

## 5. Crawl status and repeat runs

The crawler stores status information in the database:

-   Successfully indexed URLs are skipped on later indexing runs; the
    script does not automatically refresh already indexed pages.
-   URLs returning HTTP 404 or 410 are recorded as permanently
    unavailable and are not scheduled again.
-   Other request failures are recorded as failed URLs and may be
    attempted again in a later run.
-   A hostname is marked as discarded when its configured failure
    threshold is reached. Discarded hosts are skipped in later runs as
    well as the current run.

There is no command-line option in these scripts to reset a discarded
host or force a refresh of an already indexed page. Such maintenance
requires deliberate database changes. Back up the database before making
manual changes.

Discovered links are stored in the `suburls` table even when recursive
crawling is disabled.

## 6. Database and compression behavior

The crawler creates and maintains `pages.db`. The database contains:

-   `pages` --- FTS5 full-text index of page URLs and extracted text.
-   `suburls` --- parent-page and discovered-link relationships.
-   `host_status` --- persistent host-level failure and discard status.
-   `url_status` --- URL-level failure and permanent HTTP error status.

At the end of a successful `index` run, the script:

1.  Checkpoints the SQLite write-ahead log.
2.  Compresses `pages.db` into `pages_db.zip`.
3.  Removes the uncompressed `pages.db` file.

The command-line `search` and `list-suburls` modes, and the Flask
application, automatically extract `pages.db` from `pages_db.zip` when
the database file is absent. These operations do not automatically
compress or remove the extracted database afterwards.

Keep `pages_db.zip` as a backup of the indexed database. Do not copy or
compress a database while the crawler is actively writing to it. Avoid
running an indexing job at the same time as the Flask search
application; stop the web application before starting a new indexing
run.

## 7. Search from the command line

Search the index with the `search` mode:

``` bash
python "pages(1).py" search --query "machine learning"
```

The command prints up to 20 matching results. Each result includes:

-   The indexed page URL.
-   Its BM25 relevance score.
-   A text snippet showing the matching content.

For an ordinary query without double quotation marks, the command joins
the terms with `AND`. This means all terms must match. You can also
provide SQLite FTS5 query syntax explicitly. For example, to search for
a phrase:

``` bash
python "pages(1).py" search --query '"machine learning"'
```

### Export search results

Export results to JSON:

``` bash
python "pages(1).py" search \
  --query "machine learning" \
  --export results.json
```

Or export them to CSV:

``` bash
python "pages(1).py" search \
  --query "machine learning" \
  --export results.csv
```

The export contains the URL, snippet, and score. Only `.json` and `.csv`
export extensions are supported.

## 8. List and export discovered links

Use `list-suburls` to inspect links discovered during crawling:

``` bash
python "pages(1).py" list-suburls
```

The command prints up to the first 50 parent-to-child URL relationships.

To export all stored relationships to JSON:

``` bash
python "pages(1).py" list-suburls --export suburls.json
```

Or to CSV:

``` bash
python "pages(1).py" list-suburls --export suburls.csv
```

The export contains `parent_url` and `sub_url` fields.

## 9. Start the Flask search interface

After the database has been indexed, start the web application from the
project directory:

``` bash
python bf.py
```

Open the following address in your browser:

``` text
http://127.0.0.1:5000
```

Enter a search query and select **Search**. The page displays matching
URLs, snippets, and relevance scores. Selecting a result opens the
indexed page in a new browser tab.

The Flask script uses these database filenames by default:

-   `pages.db`
-   `pages_db.zip`

It also supports the `PAGES_DB` and `PAGES_ZIP` environment variables if
you need to specify different paths. The crawler script currently uses
the default filenames directly, so keep the defaults when sharing one
database between both scripts unless you also change the crawler
configuration.

The Flask server binds to `127.0.0.1` on port `5000`, so it is intended
for local use. The supplied application does not include user
authentication or production deployment configuration; do not expose
this development server directly to the public internet.

### Note about web-interface filtering

The Flask search code filters results to hostnames whose `host_status`
entry is marked `active`, and excludes URLs recorded as `failed` or
`permanent_error`. The crawler creates host-status records when it
records failures; a hostname with no recorded failures may therefore
have no `host_status` row. As written, this can cause the web interface
to omit otherwise indexed pages from such a hostname.

The command-line search does not apply the same host-status filtering.
If command-line search finds pages but the web interface does not, this
filtering difference is one possible explanation and may require a code
adjustment.

## 10. Suggested end-to-end workflow

For a first run:

1.  Install the dependencies.

2.  Create `url_list.txt` with a small number of permitted starting
    URLs.

3.  Run a shallow crawl:

    ``` bash
    python "pages(1).py" index --file url_list.txt --workers 2 --recursive --max-depth 1
    ```

4.  Test the index from the command line:

    ``` bash
    python "pages(1).py" search --query "your search terms"
    ```

5.  Start the browser interface:

    ``` bash
    python bf.py
    ```

6.  Open `http://127.0.0.1:5000`.

7.  Export search results or discovered links when needed.

For subsequent indexing runs, the crawler reuses the existing database
and skips URLs that have already been indexed.

## 11. Troubleshooting

  -----------------------------------------------------------------------
  Problem                             What to check
  ----------------------------------- -----------------------------------
  `Database not found`                Run an indexing job first, or place
                                      `pages.db` / `pages_db.zip` in the
                                      working directory.

  `No results found`                  Confirm that indexing completed,
                                      try fewer query terms, and check
                                      that the terms appear in the
                                      indexed page text.

  FTS5-related SQLite error           Check that the SQLite library
                                      bundled with Python supports FTS5.

  Database directory is not writable  Run the project from a directory
                                      where your user account can create
                                      and modify files.

  Flask results differ from CLI       Review the host-status filtering
  results                             behavior described above.

  A host is skipped on later runs     Check its `host_status` record;
                                      discarded hosts remain excluded
                                      until manually reset.

  Existing pages are not updated      Already indexed URLs are skipped.
                                      The scripts do not provide an
                                      automatic re-crawl or refresh
                                      option.
  -----------------------------------------------------------------------

## 12. Quick command reference

``` bash
# Install dependencies
python -m pip install -r requirements.txt

# Index seed URLs
python "pages(1).py" index --file url_list.txt

# Recursively crawl to depth 2
python "pages(1).py" index --file url_list.txt --recursive --max-depth 2

# Search from the terminal
python "pages(1).py" search --query "machine learning"

# Search and export results
python "pages(1).py" search --query "machine learning" --export results.csv

# List discovered links
python "pages(1).py" list-suburls

# Export discovered links
python "pages(1).py" list-suburls --export suburls.json

# Launch the web interface
python bf.py
```
