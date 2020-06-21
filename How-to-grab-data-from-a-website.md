There are 3 ways:

1. urllib

        import urllib

        # save to a local file

        urllib.urlretrieve(url_of_website, file_to_be_saved)

2. requests

        import requests

        r = requests.get(url_of_website)

        with open(file_to_be_saved, 'wb') as f:

            f.write(r.content)

3. selenium