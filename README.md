<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Host a Website on Amazon S3

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-host-a-website-on-s3)

**Author:** Md. Fahim Parvez  
**Email:** parvez22205341185@diu.edu.bd

---

![Image](http://learn.nextwork.org/relieved_purple_wise_freshwater_mussel/uploads/aws-host-a-website-on-s3_5d4474f9)

---

## Introducing Today's Project!

### Project overview

In this project, I will demonstrate hosting my very own Static website on S3. I'm doing this project to learn about the S3, which is  Amazon Simple Storage Service. All the files and the images of the website will be stored in the S3 and then making it publicaly accessible

### Tools and concepts

Services I used were Host a website in Amazon S3, Create a bucket in Amazon S3, Upload wesite content to my bucket, Configure a static wesite on Amazon S3, Make objects in my S3 bucket public and Done a secret mission which is bucket policies 

### Time, challenges, and wins

This project took me approximately 1 hour because I was documenting the process along the way. It should have taken only 45 minitues  The most challenging part was configuring the static website and Bucket policies code. It was most rewarding to see the website in the flesh 

---

## How I Set Up an S3 Bucket

### What I did in this step

In this step, I will create a bucket in Amazon S3 by opening up an iconic AWS service called Amazon S3 and create a storage space for my website files because S3 stores all the data for a static website and makes it accessible for users 

### How long it took to create the bucket

Creating an S3 bucket took me about 10-20 miniutes cause i was documenting the process at the same time and also reading all the texts in the creation process. So the original time it takes to create an S3 bucket is about 5-10 minutes because it was my first time creating an S3 bucket, it takes this much, but I think someone who regularly creates S3 buckets on AWS would take only 2-4 minitues

### Region selection

The Region I picked for my S3 bucket was Asia Pacific Mumbai ap-south-1 because it's the closest region to me 

### Understanding bucket name uniqueness

S3 bucket names are globally unique! This means that after I have created a bucket, no other AWS account in the entire world can use my bucket's name (unless I delete the bucket). 
This also means that when creating a bucket, we need to make sure the bucket's name is unique, too. 

![Image](http://learn.nextwork.org/relieved_purple_wise_freshwater_mussel/uploads/aws-host-a-website-on-s3_ba6d42ad)

---

## Upload Website Files to S3

### What I did in this step

In this step, I will upload the website content to my bucket by downloading an HTML file that sets up my website. 
Download a zip file of images for my website 
Upload both files to my S3 bucket 

### Files I uploaded

I uploaded two files to my S3 bucket - they were an index.html file, which is the Hypertext markup language flie and a file that contains multiple images in JPG, HTML files, JavaScript source files, and CSS files 

### How the files work together

Both files are necessary for this project as the index.html file contains the main HTML file for the website, and the other file contains all the necessary files for the website. We needed both of them cause only HTML gives the blueprint for the website, where the images, JavaScript, and CSS make the website complete

![Image](http://learn.nextwork.org/relieved_purple_wise_freshwater_mussel/uploads/aws-host-a-website-on-s3_a265af88)

---

## Static Website Hosting on S3

### What I did in this step

In this step, I will configure a static website on Amazon S3 after creating an S3 bucket and uploading website files. Now, I will make my website available on the internet by setting up static website hosting 
In this step, I will :
Configure my S3 bucket for static website hosting 
Visit my public website link.
 

### Understanding website hosting

Website hosting means storing a website’s files on a server that is connected to the internet so other people can access it using a web address (URL).
In very simple terms

Think of a website like a shop, and hosting as the land + building where the shop exists.

Website files (HTML, images, CSS, JS) = products

Hosting server = building

The Internet = road that lets people visit

Without hosting, no one can see a website.

### How I enabled website hosting

To enable website hosting with my S3 bucket, I go to the properties tab.
Scroll allllllllll the way down to the Static website hosting panel.
Choose Edit.
Then 
Configure the following settings:

Static web hosting: Choose Enable.

Hosting type: Choose Host a static website.

Index document: Enter index.html

### Access Control Lists (ACLs)

An ACL is a set of rules that decides who can get access to a resource
Enabling ACLs in this S3 setup lets me control who can access and do things with the objects (i.e, website files) I upload into my bucket.

With ACLs, different AWS accounts can own and control different files in my bucket. 
I have enabled ACLs so that I can manage access for each object in my bucket individually 

![Image](http://learn.nextwork.org/relieved_purple_wise_freshwater_mussel/uploads/aws-host-a-website-on-s3_c22c54c0)

---

## Bucket Endpoints

### Understanding bucket endpoint URLs

Once a static website is enabled, S3 produces a bucket endpoint URL. A bucket website endpoint URL is the public web address that Amazon S3 gives you when you enable Static Website Hosting on an S3 bucket. This URL lets people access the contents of the bucket as a website.
🪣 What it’s used for

Hosting static websites
Serving HTML, CSS, JavaScript, and images
Creating simple public websites without servers

⚙️ Key points to remember

Works only if static website hosting is enabled

Requires public read access

Supports index and error documents

Uses HTTP only (not HTTPS)

👉 To get HTTPS, you place CloudFront in front of it.

### What I saw when I tested the endpoint

When I first visited the bucket endpoint URL, I saw the 403 Forbidden, which shows the following
Code: AccessDenied
Message: Access Denied
RequestId: KJH2P665HB7YD3M4
HostId: 7tvuO0XIB1MyPNTy79oS7R8/aKSYh/qhKBFoK32t4MEHKm1xW+mQhMRnh0Frwjl8+JxkN1xjAt4=

The reason for this error was objects  (in this case, the HTML and image files I have uploaded) are private by default. This default setting helps keep my account's data secure.

The error message is telling me that my static website is being hosted by S3, but the actual HTML/image files I've uploaded are still private. It's kind of like having a bucket on display, so everyone can see the bucket, but the contents are covered up, preventing anyone from seeing what's inside.

To solve this error, we need to set the permission of the objects to public - this is why we enabled ACLs in Task 1!

![Image](http://learn.nextwork.org/relieved_purple_wise_freshwater_mussel/uploads/aws-host-a-website-on-s3_22ce4daf)

---

## Success!

### What I did in this step

In this step, I will make objects in my S3 bucket public and see my website live on the internet because of the error in the last step; the objects were private, and the website showed a 403 Forbidden error

### How I resolved the 403 error

To resolve this 403 Forbidden error, I have done these steps 

Select the Objects tab.
Select the checkboxes next to my index.html file and the folder of website assets.

In the Actions dropdown, choose Make public using ACL.

Choose Make public.

Once the green banner pops up, choose Close.

Return to the web browser tab that has the 403 Forbidden message.

Refresh the tab.


![Image](http://learn.nextwork.org/relieved_purple_wise_freshwater_mussel/uploads/aws-host-a-website-on-s3_5d4474f9)

---

## Bucket Policies

### What I did in this extension

In this project extension, I'm about to use bucket policies to control access to index.html.
I'm doing this so that it stops people from deleting my index.html file. Test my policy and showcase my secret mission in my project documentation 

### Understanding bucket policies

An alternative to ACLs is bucket policies, which are JSON-based access control rules attached to an S3 bucket that define who can access the bucket and what actions they are allowed or denied.

The benefit of using bucket policies is that they provide centralized, fine-grained, and easier-to-manage permissions, support complex conditions (such as IP address or HTTPS-only access), and are the recommended modern approach for managing S3 access.

While ACLs are useful for simple, legacy, or object-level permission scenarios—such as granting basic read/write access to another AWS account—where only very limited access control is required. Bucket policies are a bit more advanced since we're using code; the level of control you get is much higher compared to using ACLs.

![Image](http://learn.nextwork.org/relieved_purple_wise_freshwater_mussel/uploads/aws-host-a-website-on-s3_sm2sm2sm)

### What my bucket policy does

My bucket policy protects the index.html. I tested this by trying to delete the index.html file and saw an error that says failed to delete objects, my access has been denied 

---

---
