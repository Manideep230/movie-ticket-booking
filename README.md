# Movie Ticket Booking

A Streamlit application for choosing a movie, theatre, showtime and seats. View existing bookings or cancel seats from the same interface. SQLite keeps the booking history between sessions.

Built during my second-year undergraduate internship.

## Run locally

From the repository root, in a Python virtual environment, run

```sh
python -m pip install streamlit pandas
python -m streamlit run streamlit_movie_tickets.py
```

The app opens [movieDB.db](movieDB.db) relative to the working directory. Use a separate working copy for experiments because bookings change that file.

## Explore the implementation

[The Streamlit entry point](streamlit_movie_tickets.py) contains the movie and theatre queries, seat selection, booking and cancellation logic. To check persistence, book a seat, reload the app and look up the booking before cancelling it.

[create_tables.py](create_tables.py) is a database reset utility with a machine-specific path. It is unnecessary for the included database. Review its target before use.
