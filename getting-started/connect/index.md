# Connect a server

A server belongs to exactly one project. You choose its access level, and you can preview what it would send before anything is transmitted.

## Two ways to connect

MethodUse it when

brasier loginA human is at the keyboard. Approves with a short code.
Project tokenAutomation, images, fleets. No interactive step.

## With a login code

sudo brasier login

Open the dashboard, paste the code, pick the project, and confirm the access
level. The Runtime receives its credentials and starts reporting.

## With a project token

sudo brasier login --token $BRASIER_TOKEN

Create the token under [Tokens](../../cloud/tokens/). Treat it as a
secret: it can enrol servers into its project.

> One project per serverA server cannot be in two projects. To move it, disconnect and connect again; history stays with the old project unless you export it first.
