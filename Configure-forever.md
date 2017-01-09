## Forever

From http://stackoverflow.com/questions/25677701/how-to-run-meteor-forever-and-is-it-good-using-3rd-party-database

    cd my-project-meteor
    meteor bundle --directory ../my-project-node
    cd ../my-project-node/programs/server
    npm install


    # -g means globally : give access to forever to all users on the system
    sudo npm install -g forever

    sudo PORT=80 MONGO_URL=mongodb://localhost/my-project-mongodb ROOT_URL=http://localhost forever start my-project-node/main.js

    forever stop my-project-node/main.js


