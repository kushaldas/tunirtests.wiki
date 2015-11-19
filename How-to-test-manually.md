## Where to look for images?

You can visit the [Autocloud jobs page](https://apps.fedoraproject.org/autocloud/jobs/) which contains links to all Cloud image build from koji.

## How to debug/test an image?

First find a *failed* job from the above mentioned page, or you can randomly take an image from the list of jobs there, click on the left most number in the row (which is the koji build id), this will open the koji build page in another tab.

You will find the images in the results part. Now if you are testing a cloud image, you can download the qcow2 image (or say you upload it to an Openstack cloud). If you are going to test a Vagrant image, feel free to download the corresponding Vagrant image from the koji page (you can use vagrant in a remote server too).

