# API Routes

- ## Users
   - `/users`
     - **GET** get all the list of users
   - `/users/:id`
     - **GET** a user information

- ## Auth
    - `/`
      - **GET** authenticates a user
    -`/login`
      - **POST** logs user in
    -`/signup`
      - **POST**  creates a new user and logs them in


- ## Notes
  - `/notes`
    - **GET** all Notes
  - `/notes/user/:id`
    - **GET**  all Notes by the user
  - `/notes/:id`
    - **GET**  a single note
   - `/notes/:id`
     - **Post**  creates a note
   - `/notes/:id`
     - **Patch**  edit a create note
   - `/notes/:id`
     - **Delete** removed a created note (BONUS)
   - `/notes/:id/archived`
     - **Patch**  add/remove note to archived (BONUS)
    - `/notes/:id/pin`
      - **Patch**  add/removed note to pinned list

    

