With Firefox, Chrome and Opera now supporting Brotli, this tutorial will explain how to make use of it with Rails.

When you deploy a Rails app in production, you probably run `bundle exec rake assets:precompile`.

This takes all your assets, fingerprints them, puts them into the `public/assets` folder and also gzips them.

Let's say we have a javascript file, `application.js`. When you precompile the assets, Sprockets will first get the hash of the file, e.g. `475ed8544a27b1698f25996ed14442e4eb783d4633b685c0319777213d6db193`. For this article, let's call it `4..3`. Then, it copies the `application.js` to `public/assets/application-4..3.js`. Next, it compresses it, creating a `public/assets/application-4..3.js.gz` file.

Now, if your browser wants to get that file, it will make a GET request to `public/assets/application-4..3.js`. Almost every browser will include a request header: `Accept-Encoding: gzip`. This means we don't have to send plain text over the wire, we can just send the gzipped file. 

In Nginx, when you have `gzip_static on;`, that's exactly what happens. When it gets the request for `application-4..3.js`, it will first look for `application-4..3.js.gz`, and if that file exists, it will send it, along with the `Content-Encoding: gzip` header.

If the file isn't there, it will just send the `application-4..3.js` file, without the `Content-Encoding` header. (Except if you use `gzip on;`, then it will compress the `application-4..3.js` on the fly).

The newer browsers will send a longer header: `Accept-Encoding: gzip, br`. So now we can choose.

With a new pull request of [Sprockets](https://github.com/rails/sprockets/pull/372), you can now hook into the precompiling process by adding an Exporter.

https://github.com/google/ngx_brotli