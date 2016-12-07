How to get the site up and running:

1. Pull repo down
2. Make sure you have Python 2.7.12. ([Download Python 2.7.12](https://www.python.org/downloads/release/python-2712/))
3. Make sure you have pip installed for Python 2.7.12. pip should come with 2.7.12 but update pip using  the command: `python -m pip install -U pip setuptools` in a command prompt.
4. In a command prompt, install oauth2client using the command: `pip install --upgrade oauth2client`
5. In a command prompt, install TwitterSearch using the command: `pip install TwitterSearch`
6. In a command prompt, install Requests using the command: `pip install requests`
7. In a command prompt, install Django using the command: `pip install -e django/`
At This point everything should be properly installed.
8. Navigate to the repo folder on your local machine and enter the my site folder. There should be a manage.py file in this folder
9. In a command prompt, enter the command: `python manage.py runserver`
10. In your browser go to the [Home Page](http://localhost:8000/TradeNet/)

Enjoy the website!