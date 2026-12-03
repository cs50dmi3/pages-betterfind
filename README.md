# pages-betterfind
Discover the internet from a different perspective. Your own search engine, your own index, your own view of the web - no more rankings or prioritisations - pure smart web crawler, fast indexing engine, and simple search platform to explore the vast and ever-growing universe of information online.

# Install dependencies
python -m pip install -r requirements.txt

# Run the indexer and the crawler with 5 workers and recursive crawling; tested with 100 workers with very satisfactory results.
# The file urls.txt consists of urls - one url per line; tested with 1M+ urls.
python3 pages.py index --file urls.txt --workers 5 --recursive 

# Stop the crawler
<Ctrl+C>

# Run the search application
python bf.py
