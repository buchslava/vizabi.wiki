# Troubleshooting / FAQ

## EPERM error on npm install
If you get the error

    EPERM, operation not permitted, rename '...' -> '...'

Try to first clean the npm cache with the following command

    npm cache clean

And then execute npm install again.