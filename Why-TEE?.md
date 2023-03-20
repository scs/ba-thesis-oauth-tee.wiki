## The A and O
* Eliminate the need to trust your PC and your Cloud provider
   * On an enclave you don't need to trust anyone
   * If everything outside of the CPU is encrypted, nothing is easily readable
* The code does not let data escape outside of the enclave
   * This means no logging or snooping is possible

## The Login process
* Someone who has root access on a machine can see pretty much everything that is going on
* TEE eliminates this because the code is running in an enclave
* TEE additionally guarantees:
   * What code runs on the hardware
   * No one can look inside

## Database
* For this project, the decision was taken to use a simple file (on the enclave) as a DB
* No outside communication is therefore necessary

## Remote Attestation
* Ensures multiple things:
   * Enclave works correctly
   * Login needs connection
   * Real SGX Hardware and not emulated
   * Libs and Microcode is up to date
   * Enclave executes the correct code

**Creates more trust**

* Can be Local or Remote
