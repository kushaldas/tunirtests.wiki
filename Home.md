## List of new volunteers for Cloud image testing

Below are the [FAS account](https://admin.fedoraproject.org/accounts) names of the people who showed interest in helping to test Fedora Cloud images (including Atomic images). Please add your name in the end.

- smdeep
- pryanka
- farhaan
- trishnag
- adimania
- aalam
- finid
- d1ndra
- buvaneshkumar
- rahulbajaj
- akshays

## Currently activated tests

You can view the [fedora.txt](https://infrastructure.fedoraproject.org/cgit/ansible.git/tree/roles/autocloud/backend/files/fedora.txt) if you want.

    curl -O http://infrastructure.fedoraproject.org/infra/autocloud/tunirtests.tar.gz
    tar -xzvf tunirtests.tar.gz
    sudo python3 -m unittest tunirtests.cloudservice.TestAtomic01Status -v
    ## sudo python3 -m unittest tunirtests.nongatingtests.TunirNonGatingtests -v
    ## sudo python3 -m unittest tunirtests.nongatingtests.TunirNonGatingtestBzip2 -v
    ## sudo python3 -m unittest tunirtests.nongatingtests.TunirNonGatingtestsCpio -v
    ## sudo python3 -m unittest tunirtests.nongatingtests.TunirNonGatingtestDiffutills -v
    ## sudo python3 -m unittest tunirtests.nongatingtests.TunirNonGatingtestaudit -v
    ## sudo python3 -m unittest tunirtests.selinux.TestSELinux -v
    ## sudo python3 -m unittest tunirtests.sshkeygentest.sshkeygenTest -v
    ## sudo python3 -m unittest tunirtests.testumountroot.TestUmountRoot -v
    sudo python3 -m unittest tunirtests.cloudtests.TestBase -v
    sudo python3 -m unittest tunirtests.cloudtests.TestCloudtmp -v
    sudo python3 -m unittest tunirtests.cloudtests.Testtmpmount -v
    sudo python3 -m unittest tunirtests.cloudtests.Testnetname -v
    python3 -m unittest tunirtests.cloudtests.TestJournalWritten -v
    sudo systemctl stop crond.service
    @@ sudo systemctl disable crond.service
    @@ sudo reboot
    POLL
    ## sudo python3 -m unittest tunirtests.testreboot.TestReboot -v
    sudo python3 -m unittest tunirtests.cloudservice.TestServiceManipulation -v
    python3 -m unittest tunirtests.cloudtests.TestJournalWrittenAfterReboot -v
    @@ sudo reboot
    POLL
    sudo python3 -m unittest tunirtests.cloudservice.TestServiceAfter -v
    sudo python3 -m unittest tunirtests.atomictests.TestDockerInstalled -v
    sudo python3 -m unittest tunirtests.atomictests.TestDockerStorageSetup -v
    sudo python3 -m unittest tunirtests.atomictests.TestAtomicFirstBootRun -v
    sudo python3 -m unittest tunirtests.atomictests.TestAtomicCommand -v
    sudo python3 -m unittest tunirtests.atomictests.TestAtomicDockerImage -v
    sudo python3 -m unittest tunirtests.atomictests.TestRootMount -v
    sudo python3 -m unittest tunirtests.atomictests.Testreadonlymount -v
    sudo python3 -m unittest tunirtests.atomictests.TestDockerDaemon -v