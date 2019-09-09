# Installing MongoDB

## Linux

1. `sudo apt update`

2. `sudo apt install -y mongodb`

That's it (if the MongoDB server is on your local machine)!

_Please note that MongoDB will prevent any external connection by default._

### If your mongodb server is *not* on your local machine, there are a few more steps

3. Create a user account for your server

  - On the MongoDB server machine, run `mongo` to entire the mongo shell
  - (to be finished)

4. Allow port `27017` over tcp in linux
5. Add remote host to mongodb