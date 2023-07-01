
![Screenshot (26)](https://github.com/JanetIfeoma/scissors-url/assets/108590608/21a4547f-765e-4001-998a-bfb77e455556)

_When a user named Tamina has logged in, this is what the home page looks like_
***


# **Scissors URL Shortener Documentation**


* [This is the Live site](https://scisso.onrender.com)
### This app was built as a capstone project by [Janet](https://www.github.com/Janetifeoma), a Backend Engineering student at [AltSchool Africa](https://altschoolafrica.com/schools/engineering).

## Table of Contents

- [File Structure](#file-structure)
- [Dependencies](#dependencies)
- [Installation](#installation)
- [Configuration](#configuration)
- [Routes](#routes)
    - [Home Page](#home-page)
    - [URL Shortening](#url-shortening)
    - [Link Redirection](#link-redirection)
    - [Link History](#link-history)
    - [Link Added](#link-added)
    - [QR Code Generation](#qr-code-generation)
- [Deployment](#deployment)
- [API Documentation](#api-documentation)
- [License](#license)





## File Structure

- __init__.py
- models.py
- views.py
- settings.py
- auth.py
- static/
   - qr_codes
- website/
   - templates/
      - base.html
      - home.html
      - link_added.html
      - link_history.html
      - qr_code.html
   - static/
       - css/
          - style.css
- requirements.txt
- main.py
- run.py

## Dependencies

- Python 3.9
- Flask 2.0.1
- SQLAlchemy 1.4.22
- WTForms 3.0.0
- qrcode 7.3




## Installation

1. Clone the repository:
git clone https://github.com/JanetIfeoma/scissors-url.git

2. Change into the project directory:
cd scissors-url-shortener

3. Create and activate a virtual environment:
python3 -m venv env
env\Scripts\activate

4. Install the required dependencies:
pip install -r requirements.txt

5. Run the app:
flask run

6. Access the app in your web browser at `http://localhost:5000`.

## Configuration

No additional configuration is required for the Scissors URL Shortener app.

## Routes

### Home Page

- URL: `/`
- Method: `GET`, `POST`
- Functionality: Displays a form to enter the original URL. On form submission, generates a unique short URL and saves the original and shortened URLs in the database. Displays the shortened URL and a QR code for the shortened URL.

### URL Shortening

- URL: `/shorten_url`
- Method: `POST`
- Functionality: Validates the submitted form data. Generates a unique short URL. Saves the original URL, short URL, and timestamp in the database.

### Link Redirection

- URL: `/<short_url>`
- Method: `GET`
- Functionality: Retrieves the original URL corresponding to the provided short URL from the database. Updates the link visit count. Redirects the user to the original URL.

### Link History

- URL: `/link_history`
- Method: `GET`
- Functionality: Retrieves all links associated with the current user from the database. Displays a table with the links, their original URLs, short URLs, and creation timestamps.

### Link Added

- URL: `/link_added`
- Method: `GET`
- Functionality: Displays a confirmation message with the original and shortened URLs of the newly added link. Displays a QR code for the shortened URL.

### QR Code Generation

- URL: `/generate_qr_code/<short_url>`
- Method: `GET`
- Functionality: Generates a QR code image for the provided short URL. Displays the QR code image.


## Deployment

This app was deployed using render. This is the live site [click here](https://scisso.onrender.com)

## API Documentation

The Scissors URL Shortener app does not provide a public API. The functionality is designed for use within the app itself.


## License

The Scissors URL Shortener app is released under the MIT License. See the [LICENSE](https://github.com/JanetIfeoma/scissors-url-shortener/blob/main/LICENSE) file for more details.

