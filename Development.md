# Development environment setup

Work in progress

```sh
git clone https://github.com/marcelherd/TekkenLearningPlatform.git
cd TekkenLearningPlatform/tlp-recorder

# Install dependencies
yarn install
# Set up database
yarn prisma migrate dev
# Create the config file, see section below for specifics
touch .env

cd ../tlp-webapp
yarn install
```