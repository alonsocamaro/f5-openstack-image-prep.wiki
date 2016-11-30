TODO:

# Unlicensing ###################################################################################################

At time of this writting after unlicensing we must manually wait for the iControlREST API to be available again.

This should be improved by:
- Waiting the iControlREST API to be available from the BIG-IP's BIG-IQ license script
- The HEAT template should implement and waitcondition which the BIG-IQ license script should signal once the API is available again

