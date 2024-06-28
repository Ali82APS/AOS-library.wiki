 <h1 align="center">AOS</h1>

*___How to setup [AOS](https://michalsnik.github.io/aos/)___*

 <hr>
 
 ## 1.add css CDN to `<head>`:
>```sh
><link href="https://unpkg.com/aos@2.3.1/dist/aos.css" rel="stylesheet">
>```
## 2. add js CDN before close `</body>`
>```sh
><script src="js/wow.min.js"></script>
>```
>```sh
><script>
> new WOW().init();
> </script>
>```

## 3. Set animation using data-aos attribute:
>```sh
><div data-aos="fade-in"></div>
>```
## And adjust behaviour by using data-aos-* attributes:
>```sh
><div
> data-aos="fade-up"
> data-aos-offset="200"
> data-aos-delay="50"
> data-aos-duration="1000"
> data-aos-easing="ease-in-out"
> data-aos-mirror="true"
> data-aos-once="false"
> data-aos-anchor-placement="top-center">
></div>
>```

 <h2 align="end">Done!</h2>