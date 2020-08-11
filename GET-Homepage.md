Wilma's homepage can be accessed´when logged in using this documentation:

***
Basepath for homepage: `https://<your_wilma_server>/index_json`
***
### Obtaining the Homepage
You can obtain user's homepage by making an GET request to `Basepath for homepage`:
You'll get this as a **successful response** (basic user):
````
    {
      "LoginResult": "Ok",
      "WilmaId": "888f7a471f187aedd6a258c4b67e2154s5741ds1",
      "ApiVersion": 10,
      "FormKey": "student:87654:1f8ef7cc65954655a34a2312145",
      "ConnectIds": [],
      "Name": "Developer From Jokela",
      "Type": 2,
      "PrimusId": 87654,
      "School": "Example school",
      "Exams": [],
      "Observations": [],
      "News": [],
      "Groups": [],
      "Photo": "\/9j\/4AAQSkZJRgABAQEAYABgAAD\/2wBDAAIBAQIBAQICAgICAgICAwUDAwMDAwYEBAMFBwYHBwcGBwcICQsJCAgKCAcHCg0KCgsMDAwMBwkODw0MDgsMDAz\/2wBDAQICAgMDAwYDAwYMCAcIDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAz\/wAARCACLAIIDASIAAhEBAxEB\/8QAHwAAAQUBAQEBAQEAAAAAAAAAAAECAwQFBgcICQoL\/8QAtRAAAgEDAwIEAwUFBAQAAAF9AQIDAAQRBRIhMUEGE1FhByJxFDKBkaEII0KxwRVS0fAkM2JyggkKFhcYGRolJicoKSo0NTY3ODk6Q0RFRkdISUpTVFVWV1hZWmNkZWZnaGlqc3R1dnd4eXqDhIWGh4iJipKTlJWWl5iZmqKjpKWmp6ipqrKztLW2t7i5usLDxMXGx8jJytLT1NXW19jZ2uHi4+Tl5ufo6erx8vP09fb3+Pn6\/8QAHwEAAwEBAQEBAQEBAQAAAAAAAAECAwQFBgcICQoL\/8QAtREAAgECBAQDBAcFBAQAAQJ3AAECAxEEBSExBhJBUQdhcRMiMoEIFEKRobHBCSMzUvAVYnLRChYkNOEl8RcYGRomJygpKjU2Nzg5OkNERUZHSElKU1RVVldYWVpjZGVmZ2hpanN0dXZ3eHl6goOEhYaHiImKkpOUlZaXmJmaoqOkpaanqKmqsrO0tba3uLm6wsPExcbHyMnK0tPU1dbX2Nna4uPk5ebn6Onq8vP09fb3+Pn6\/9oADAMBAAIRAxEAPwD9\/KKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAprPinVEzY\/XFADjIc9qQSknt+FfOH7dH\/BSzwL+wzpUdvqvn6\/4uv4vNstBsJFEzKchZZnbiGLIxuILHnarYIr8yvix\/wWc\/aB+NniNbLw9rFv4TS6Oy30vw7paXN1MP96ZJJSevMYWvsMi4GzTM6X1mnFQpfzSdk\/TufEZ\/x\/lWVVfq9RudX+WKu169j9wxPkUvnZ7V+Cs37Zn7WHwnQ6xfeKvizpdrHy9zrGkO9qg9xcwNGPyFfQ37Kf8AwcB69pOoWen\/ABb0e31nSZWWNtc0OHy7m2BGPMlg3bJFGct5RVsZ2oxwp9TG+GeaUqbqYWUa1v5Xd\/ceRgPFTK61VUsTCdHm2c1ofrJ5vFKHJHaue+HPxK0T4t+CNP8AEfhzUrTWNF1WIT2d3byBo51PHB7EEEEHkEEEZGK6BPu1+eTjKEnGas1ofpdOpCpBTg7p63JKKKKRYUUUUAFFFFABRRRQAUUUHpQA3PJrxv8Abo\/aqsv2OP2btf8AG9ysVzfWyraaXZu+w315KdkUfrgEl3KglY45Gwdteyqa\/L3\/AIOL\/iBc28fwv8LI7i0uJL7VpVB4d4xFEmfoJnx9TX0XCeUxzLNqOEqfC3d+i1f5HzPGOcSyzKK2Lp\/ElZer0X5nyh+x7+yt4y\/4KhftK6ze6zrOoLbSS\/2n4q8QldzqXO1YIs5QSsoKxqfljSPOCqqjftN+z1+yd4A\/Zc8KDSvBPhqw0WJlUTzom+7vCOjSzNl5D\/vE47Yrw7\/gib8IrL4c\/sEeG9TjhC6j4wmuNYvJcfM+ZWjh59BDHH+JPrX1zsAzXt8c8SVsXjp4Ki+WhSfLGK0WmjuvNnz\/AABwvQweAhjsQuevVSk5PXfVf8EjktkmTawDD3FfEH\/BRL\/gj54V+P8A4W1DxN8PNNsfC\/j+2RpxFaxrDZa4wGTHKi4VJGI4lAGGPzbgePuQoGpjRgLXyeVZxisurrEYWbjJP5PyZ9dnGRYPM8PLD4qCkmvmvNH4p\/8ABH\/9tLVf2V\/2jYfh54ie4svCPjDUDp97aXm6I6HqufLjlKEfIWkVYZFOMEqxIEfP7WxksB+tfhx\/wW0+FkHwf\/b11S90kC2HijS7TxKmwYEN0ZJYZGH1e2WQn1kb0r9l\/wBnnx4fil8BfBniZhhvEGh2WokHsZoEk\/8AZq+58QsPQxFPDZ5QXL7eN5JfzK1\/8vkfAeG2KrYerisiru\/sJe63\/K9jtaKKK\/NT9XCiiigAooooAKKKKACiiigBmea\/L7\/g4v8AAFxN\/wAKv8UIrG1t3vtIlIHCPIIpEye2RG\/5V+oRHy141+3T+yvZfth\/s0+IPBNxJ9lvrpUu9KuyoP2O8hbdE\/IPyEgo4GCY5JFBG7I+i4TzeOW5tRxc\/hT19Ho\/wZ8vxnk8szyavhIfE1deq1X5HlX\/AARO+LNn8Rf2CPDOmxShr3whPc6NdoTyhWZpIv8AyFJH+IPpX1zmvwT\/AGNP2sPGX\/BL\/wDaR1ix1vR7z7N5v9m+KvD8j4l\/dnKTQnOwyLlijcrIjnnDKw\/aX9n39qzwF+1D4Qi1jwT4j07WrdgPOhSTbdWj9Sk0Jw8bD0YdMEZBFe3xzw3XweOnjaK5qNV80ZLVa62fY8Dw\/wCKcPjMBDA1ny16SUZRej00TXc9HAAOf60yaTaMnp3qKS7SGEu7oiLyWY4AH1r4o\/4KJ\/8ABX7wt+zl4a1Dw18P9T0\/xR8Q542hD27C4stCJBHmTuDtaQclYgScgbwoI3fJ5XlGLzCvHD4WDlJ\/cvNvofX5vnmCy7DSxOKqKMV979F1Phf\/AILcfFSD4uft7alZaSBdnwtpNn4cURtuE90HlncD6PcrGR6xt0r9lP2d\/AjfC34CeC\/DLnLeH9CstOJIxkw26Rn\/ANBr8f8A\/gkT+xXrH7V37SEXxB8RxXFz4S8Jal\/aV9fXS7jreqA+YkOTjcRIVllOD91UI+fj9sYBiMewr7rxAr0MPSwuSYdqXsI+8\/7ztf8Az+Z8B4bYavia2Kz3ER5fby91P+Vbf15EtFFFfmh+rhRRRQAUUUUAFFFFABSM2KXNMkPzUAKG\/wA5rD8dePtF+Gfhe71nxDqthouk2C77i8vZ1hhhHQbnbjkkAepIA5rxX9vv\/gob4U\/YT8Cxz6ht1jxXqscn9j6DDKEluyv\/AC0kbnyoQcBnIPXChjxX5BeK\/Hfxt\/4KqfHW3sfL1DxTqZdpLXTLMNBpHh+PDZkIJ2QpjjzZW3vwoLMVWvteG+C6+Y03jMTNUaC3m\/Lt\/mfAcUcd0MsqrBYWDrYh7RXS\/c+hf+CrP7YX7Nn7Tb7dD0rxJ4g8dadGYrXxPpEKWVowBI8md5vmuIwcEFYmwM7JFBbPwNpusXXh+9S9sbu50+7TAWe3lMMiD03KQR+Ffql+zT\/wb7+HdJsIr74qeJL7Xb5lBbStHf7JYwnJyrTEebN16jywORg9a+s\/AX\/BOD4FfDuAJp\/wt8GyEf8ALS905L6T\/vqbef1r9Dw3HWR5Jh\/7PwiniI95bfK\/T5H5tifD\/P8APcV\/aOLcMPJ\/y3v87dT8GNf+OfjPxfp\/2TVPGnivVbXtBd61cTx46fdZyOlL8HbjwVpvj2wl8e2Pia98KxENdWvh+SGK8mHGFVpWVdp5z8yn0YV\/QXe\/sY\/CDUIvLn+Fnw7lUjGG8O2h\/wDadeP\/ABb\/AOCMnwE+KdtL5XhN\/C94+4rdaFctatGx7hDui47AoR7VrQ8VsqnF0Z4aVJS0bjbS\/XSxnivCLOITjXjiVVcdUpX6dNTV\/YW\/bN+AvxU8GaR4P+F2p6boX9nW4itfDNxF9gu4AFLFVjb\/AFp6lmQvnDMSeTX0os3H44PFfix+2J\/wRR+In7ONlP4h8F3dz8QvD+nt55W0t2i1mwAbcH8lSfN2kA74SG4yIwK7b\/gnd\/wWu1f4cX9l4P8AjFfz6z4bbFva+JZGL3umYIA+1cEzRd\/N\/wBYmOfMDZT43NOCqWLoSzLIq3to7yi\/jXy6\/mfa5Px1WwNeOWcQUPYSekZL4H\/kfroJMmlL1T0bWrfXdPgvLO4gurO6jWWCeGQSRzoRkMrDggjkYq41fmjunY\/Vk01dDqKKKBhRRRQAUUUUARl9g\/nXnv7UH7Q+ifst\/A7XvHOvt\/oOiw5WFWw93MxCRQp\/tO7Kv4k9BXoGdwP0zX5Of8HBv7RMuu\/Evwp8LrSY\/YtEtxr2pIrfLJcy744Aw9UjWU4P\/PVT6V9Fwpkn9rZnTwn2W7y8orf\/ACPluMs\/\/sfKqmNXxWtFf3nt9258qaBpPxF\/4Kg\/th7JZ\/tXiXxVcGW4mIP2TQrFD1C5+WKFDtVfvO2Mtucsf29\/ZO\/ZJ8I\/sd\/Cm18LeErHyoxiS9vZgDdanPjDTTP\/ABE9AOiqAqgKAK+W\/wDgg1+y5b\/Db9nW6+JF5Aja74\/lIt5nUF4NPhdkjRT28x98jYxuxGDnYpr72Vfl6V9J4g8RPEYl5Xg\/doUfdSXVrr8np+J8x4c8M+wwqzbG+9iK3vNvon29VqOVATnvTioIpsfHFPr85P1ATbmk2YHelLYoLDFAEUkeV+or81f+Cx3\/AATCsdZ0DVfi98PdMS21eyVrvxPpsCYj1CEDc95Gn8MyAbnAGHXLcuvzfpb95fWopIBJkHoeDXsZFneJyrFxxeGeq3XRrszweIsgw2cYOWFxK32fVPuj8sf+CGH7ftxYazD8FfFd8ZrS4VpfCdzK\/MLKpeSxLcZXAZ4weRh1HG0L+qIO4fWvwG\/b2+BV1+wj+3DqVl4Z3aZbWF3b+JvDDR\/ILSFpDJEieixSxSRgdMRgV+4X7OXxitf2gPgT4T8aWQVYPEulwX3lg\/6lnQF4zyeVfcp9Cpr7HxCymhzUs6wStSxCv6Str\/XqfEeGub1+WtkeNd6uHdvWN9Pu\/wAju1+7S0ifdpa\/Nj9VCiiigAooooAhf5I6\/ns\/4KS+Nbr4j\/t1fFrUdoa4OvSadCqngi0RLOP8\/IUn3JPev6E5AfLr8Of2g\/8AgmV8efGfx+8cavYfDzU7my1XxBf3ttcC6tgJ45Lh3Rx+8z8y4P41+p+FOKwmGx1aripqHuWTem7\/AOAfkXi7hcZicFQpYWm5+\/dpK+yP2X+Bngqz+E3wZ8K+FrOT\/RvDuk2umxFjyVhhSME+p+Xn611gv4s48xPzr8H\/APh2z+1Bz\/xSHi\/nk\/8AE5T\/AOP0v\/Dtr9qD\/oUPF\/8A4OY\/\/j9FXgLBVJubzKnd\/wBdzLD+IOZUqUaSyypZKx+8H9ow\/wDPRPzo\/tKL\/non51+D\/wDw7a\/ag\/6FDxf\/AODmP\/4\/R\/w7a\/ag\/wChQ8X\/APg5j\/8Aj9Z\/8Q+wP\/Qyp\/18zb\/iI+Zf9C2ofvB\/aUP\/AD0T86P7Si\/56J+dfg\/\/AMO2v2oP+hQ8X\/8Ag5j\/APj9H\/Dtr9qD\/oUPF\/8A4OY\/\/j9H\/EPsD\/0Mqf8AXzD\/AIiPmX\/QtqH7v\/2hF\/z0T86Dfw\/89E\/Ovwg\/4dtftQf9Ch4v\/wDBzH\/8fo\/4dtftQf8AQoeL\/wDwcx\/\/AB+j\/iH2B\/6GVP8Ar5h\/xEfMv+hbUPpz\/g4r+H1u0nwx8XQKgm3Xmj3Ei8M6sI5ogfpsmwOxc+te4\/8ABBHxtL4l\/YPj0qXbt8L6\/f2EJHUpI63nP\/ArpwPYAdq\/Ou+\/4Ji\/tJ6xEqXngXxLdoh3Ks+pwyKp9QGmIB9xX6N\/8EUv2dvHP7NvwM8V6T450C58P3l9rxureGaWNzJGYIkLjYxGMoa9nialgcNwrTy6GJjVnTndW7Nv\/M8XhSrj8VxbPMamGlShUg077X0\/yPtMHIpaRPu0tfi5+7BRRRQAUUUUAM2GlEQAp1FACYo20tFACYoxS0UAJijFLRQAmKMUtFADSvFNEW1u9SUUB5iAYFLRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAf\/\/Z",
      "EarlyEduUser": false,
      "Roles": []
    }
````

#### What do these mean?
* `Type` is your User type. Click [here](https://github.com/developerfromjokela/wilma_api/wiki/Enums) to see what each number means
* `FormKey` is a token of some sort, used in every POST request to Wilma. I don't have any idea what's the practical use of this, but Visma decided, we don't have any options to ignore it
* `PrimusId` is every person's ID from a database called `Primus`. Primus is a database for storing every person's information, from students to teachers and people who work for the school
* `WilmaId` is a unique key to every Wilma server
* `Photo` is user's profile image in Base64 encoding (you can also get the profile picture (as an image file) by making a request to `https://<your_wilma_server>/profiles/photo`)

You'll get this as a **successful response** (role user):
````
{
   "LoginResult":"Ok",
   "WilmaId":"a6dafb02a6bfb0b02201cf796e83f7958ab89e4d",
   "ApiVersion":11,
   "FormKey":"passwd:1234:1bf7c072c4dc1bf0e352b85dc1216458952ca",
   "ConnectIds":[

   ],
   "Roles":[
      {
         "Name":"Developer From Jokela",
         "Type":7,
         "PrimusId":1234,  
         "FormKey":"passwd:1234:1bf7c072c4dc1bf0e352b85dc1216458952ca",
         "Photo":"",
         "EarlyEduUser":false
      },
      {
         "Slug":"\/!025678",
         "Name":"Developer From Jokela",
         "Type":2,
         "PrimusId":5678,
         "FormKey":"student:5678:1bf7c072c4dc1bf0jjdhs35dc1216458952ca",
         "Photo":"\/9j\/4AAQSkZJRgABAQEAYABgAAD\/2wBDAAIBAQIBAQICAgICAgICAwUDAwMDAwYEBAMFBwYHBwcGBwcICQsJCAgKCAcHCg0KCgsMDAwMBwkODw0MDgsMDAz\/2wBDAQICAgMDAwYDAwYMCAcIDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAwMDAz\/wAARCACLAIIDASIAAhEBAxEB\/8QAHwAAAQUBAQEBAQEAAAAAAAAAAAECAwQFBgcICQoL\/8QAtRAAAgEDAwIEAwUFBAQAAAF9AQIDAAQRBRIhMUEGE1FhByJxFDKBkaEII0KxwRVS0fAkM2JyggkKFhcYGRolJicoKSo0NTY3ODk6Q0RFRkdISUpTVFVWV1hZWmNkZWZnaGlqc3R1dnd4eXqDhIWGh4iJipKTlJWWl5iZmqKjpKWmp6ipqrKztLW2t7i5usLDxMXGx8jJytLT1NXW19jZ2uHi4+Tl5ufo6erx8vP09fb3+Pn6\/8QAHwEAAwEBAQEBAQEBAQAAAAAAAAECAwQFBgcICQoL\/8QAtREAAgECBAQDBAcFBAQAAQJ3AAECAxEEBSExBhJBUQdhcRMiMoEIFEKRobHBCSMzUvAVYnLRChYkNOEl8RcYGRomJygpKjU2Nzg5OkNERUZHSElKU1RVVldYWVpjZGVmZ2hpanN0dXZ3eHl6goOEhYaHiImKkpOUlZaXmJmaoqOkpaanqKmqsrO0tba3uLm6wsPExcbHyMnK0tPU1dbX2Nna4uPk5ebn6Onq8vP09fb3+Pn6\/9oADAMBAAIRAxEAPwD9\/KKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAooooAKKKKACiiigAprPinVEzY\/XFADjIc9qQSknt+FfOH7dH\/BSzwL+wzpUdvqvn6\/4uv4vNstBsJFEzKchZZnbiGLIxuILHnarYIr8yvix\/wWc\/aB+NniNbLw9rFv4TS6Oy30vw7paXN1MP96ZJJSevMYWvsMi4GzTM6X1mnFQpfzSdk\/TufEZ\/x\/lWVVfq9RudX+WKu169j9wxPkUvnZ7V+Cs37Zn7WHwnQ6xfeKvizpdrHy9zrGkO9qg9xcwNGPyFfQ37Kf8AwcB69pOoWen\/ABb0e31nSZWWNtc0OHy7m2BGPMlg3bJFGct5RVsZ2oxwp9TG+GeaUqbqYWUa1v5Xd\/ceRgPFTK61VUsTCdHm2c1ofrJ5vFKHJHaue+HPxK0T4t+CNP8AEfhzUrTWNF1WIT2d3byBo51PHB7EEEEHkEEEZGK6BPu1+eTjKEnGas1ofpdOpCpBTg7p63JKKKKRYUUUUAFFFFABRRRQAUUUHpQA3PJrxv8Abo\/aqsv2OP2btf8AG9ysVzfWyraaXZu+w315KdkUfrgEl3KglY45Gwdteyqa\/L3\/AIOL\/iBc28fwv8LI7i0uJL7VpVB4d4xFEmfoJnx9TX0XCeUxzLNqOEqfC3d+i1f5HzPGOcSyzKK2Lp\/ElZer0X5nyh+x7+yt4y\/4KhftK6ze6zrOoLbSS\/2n4q8QldzqXO1YIs5QSsoKxqfljSPOCqqjftN+z1+yd4A\/Zc8KDSvBPhqw0WJlUTzom+7vCOjSzNl5D\/vE47Yrw7\/gib8IrL4c\/sEeG9TjhC6j4wmuNYvJcfM+ZWjh59BDHH+JPrX1zsAzXt8c8SVsXjp4Ki+WhSfLGK0WmjuvNnz\/AABwvQweAhjsQuevVSk5PXfVf8EjktkmTawDD3FfEH\/BRL\/gj54V+P8A4W1DxN8PNNsfC\/j+2RpxFaxrDZa4wGTHKi4VJGI4lAGGPzbgePuQoGpjRgLXyeVZxisurrEYWbjJP5PyZ9dnGRYPM8PLD4qCkmvmvNH4p\/8ABH\/9tLVf2V\/2jYfh54ie4svCPjDUDp97aXm6I6HqufLjlKEfIWkVYZFOMEqxIEfP7WxksB+tfhx\/wW0+FkHwf\/b11S90kC2HijS7TxKmwYEN0ZJYZGH1e2WQn1kb0r9l\/wBnnx4fil8BfBniZhhvEGh2WokHsZoEk\/8AZq+58QsPQxFPDZ5QXL7eN5JfzK1\/8vkfAeG2KrYerisiru\/sJe63\/K9jtaKKK\/NT9XCiiigAooooAKKKKACiiigBmea\/L7\/g4v8AAFxN\/wAKv8UIrG1t3vtIlIHCPIIpEye2RG\/5V+oRHy141+3T+yvZfth\/s0+IPBNxJ9lvrpUu9KuyoP2O8hbdE\/IPyEgo4GCY5JFBG7I+i4TzeOW5tRxc\/hT19Ho\/wZ8vxnk8szyavhIfE1deq1X5HlX\/AARO+LNn8Rf2CPDOmxShr3whPc6NdoTyhWZpIv8AyFJH+IPpX1zmvwT\/AGNP2sPGX\/BL\/wDaR1ix1vR7z7N5v9m+KvD8j4l\/dnKTQnOwyLlijcrIjnnDKw\/aX9n39qzwF+1D4Qi1jwT4j07WrdgPOhSTbdWj9Sk0Jw8bD0YdMEZBFe3xzw3XweOnjaK5qNV80ZLVa62fY8Dw\/wCKcPjMBDA1ny16SUZRej00TXc9HAAOf60yaTaMnp3qKS7SGEu7oiLyWY4AH1r4o\/4KJ\/8ABX7wt+zl4a1Dw18P9T0\/xR8Q542hD27C4stCJBHmTuDtaQclYgScgbwoI3fJ5XlGLzCvHD4WDlJ\/cvNvofX5vnmCy7DSxOKqKMV979F1Phf\/AILcfFSD4uft7alZaSBdnwtpNn4cURtuE90HlncD6PcrGR6xt0r9lP2d\/AjfC34CeC\/DLnLeH9CstOJIxkw26Rn\/ANBr8f8A\/gkT+xXrH7V37SEXxB8RxXFz4S8Jal\/aV9fXS7jreqA+YkOTjcRIVllOD91UI+fj9sYBiMewr7rxAr0MPSwuSYdqXsI+8\/7ztf8Az+Z8B4bYavia2Kz3ER5fby91P+Vbf15EtFFFfmh+rhRRRQAUUUUAFFFFABSM2KXNMkPzUAKG\/wA5rD8dePtF+Gfhe71nxDqthouk2C77i8vZ1hhhHQbnbjkkAepIA5rxX9vv\/gob4U\/YT8Cxz6ht1jxXqscn9j6DDKEluyv\/AC0kbnyoQcBnIPXChjxX5BeK\/Hfxt\/4KqfHW3sfL1DxTqZdpLXTLMNBpHh+PDZkIJ2QpjjzZW3vwoLMVWvteG+C6+Y03jMTNUaC3m\/Lt\/mfAcUcd0MsqrBYWDrYh7RXS\/c+hf+CrP7YX7Nn7Tb7dD0rxJ4g8dadGYrXxPpEKWVowBI8md5vmuIwcEFYmwM7JFBbPwNpusXXh+9S9sbu50+7TAWe3lMMiD03KQR+Ffql+zT\/wb7+HdJsIr74qeJL7Xb5lBbStHf7JYwnJyrTEebN16jywORg9a+s\/AX\/BOD4FfDuAJp\/wt8GyEf8ALS905L6T\/vqbef1r9Dw3HWR5Jh\/7PwiniI95bfK\/T5H5tifD\/P8APcV\/aOLcMPJ\/y3v87dT8GNf+OfjPxfp\/2TVPGnivVbXtBd61cTx46fdZyOlL8HbjwVpvj2wl8e2Pia98KxENdWvh+SGK8mHGFVpWVdp5z8yn0YV\/QXe\/sY\/CDUIvLn+Fnw7lUjGG8O2h\/wDadeP\/ABb\/AOCMnwE+KdtL5XhN\/C94+4rdaFctatGx7hDui47AoR7VrQ8VsqnF0Z4aVJS0bjbS\/XSxnivCLOITjXjiVVcdUpX6dNTV\/YW\/bN+AvxU8GaR4P+F2p6boX9nW4itfDNxF9gu4AFLFVjb\/AFp6lmQvnDMSeTX0os3H44PFfix+2J\/wRR+In7ONlP4h8F3dz8QvD+nt55W0t2i1mwAbcH8lSfN2kA74SG4yIwK7b\/gnd\/wWu1f4cX9l4P8AjFfz6z4bbFva+JZGL3umYIA+1cEzRd\/N\/wBYmOfMDZT43NOCqWLoSzLIq3to7yi\/jXy6\/mfa5Px1WwNeOWcQUPYSekZL4H\/kfroJMmlL1T0bWrfXdPgvLO4gurO6jWWCeGQSRzoRkMrDggjkYq41fmjunY\/Vk01dDqKKKBhRRRQAUUUUARl9g\/nXnv7UH7Q+ifst\/A7XvHOvt\/oOiw5WFWw93MxCRQp\/tO7Kv4k9BXoGdwP0zX5Of8HBv7RMuu\/Evwp8LrSY\/YtEtxr2pIrfLJcy744Aw9UjWU4P\/PVT6V9Fwpkn9rZnTwn2W7y8orf\/ACPluMs\/\/sfKqmNXxWtFf3nt9258qaBpPxF\/4Kg\/th7JZ\/tXiXxVcGW4mIP2TQrFD1C5+WKFDtVfvO2Mtucsf29\/ZO\/ZJ8I\/sd\/Cm18LeErHyoxiS9vZgDdanPjDTTP\/ABE9AOiqAqgKAK+W\/wDgg1+y5b\/Db9nW6+JF5Aja74\/lIt5nUF4NPhdkjRT28x98jYxuxGDnYpr72Vfl6V9J4g8RPEYl5Xg\/doUfdSXVrr8np+J8x4c8M+wwqzbG+9iK3vNvon29VqOVATnvTioIpsfHFPr85P1ATbmk2YHelLYoLDFAEUkeV+or81f+Cx3\/AATCsdZ0DVfi98PdMS21eyVrvxPpsCYj1CEDc95Gn8MyAbnAGHXLcuvzfpb95fWopIBJkHoeDXsZFneJyrFxxeGeq3XRrszweIsgw2cYOWFxK32fVPuj8sf+CGH7ftxYazD8FfFd8ZrS4VpfCdzK\/MLKpeSxLcZXAZ4weRh1HG0L+qIO4fWvwG\/b2+BV1+wj+3DqVl4Z3aZbWF3b+JvDDR\/ILSFpDJEieixSxSRgdMRgV+4X7OXxitf2gPgT4T8aWQVYPEulwX3lg\/6lnQF4zyeVfcp9Cpr7HxCymhzUs6wStSxCv6Str\/XqfEeGub1+WtkeNd6uHdvWN9Pu\/wAju1+7S0ifdpa\/Nj9VCiiigAooooAhf5I6\/ns\/4KS+Nbr4j\/t1fFrUdoa4OvSadCqngi0RLOP8\/IUn3JPev6E5AfLr8Of2g\/8AgmV8efGfx+8cavYfDzU7my1XxBf3ttcC6tgJ45Lh3Rx+8z8y4P41+p+FOKwmGx1aripqHuWTem7\/AOAfkXi7hcZicFQpYWm5+\/dpK+yP2X+Bngqz+E3wZ8K+FrOT\/RvDuk2umxFjyVhhSME+p+Xn611gv4s48xPzr8H\/APh2z+1Bz\/xSHi\/nk\/8AE5T\/AOP0v\/Dtr9qD\/oUPF\/8A4OY\/\/j9FXgLBVJubzKnd\/wBdzLD+IOZUqUaSyypZKx+8H9ow\/wDPRPzo\/tKL\/non51+D\/wDw7a\/ag\/6FDxf\/AODmP\/4\/R\/w7a\/ag\/wChQ8X\/APg5j\/8Aj9Z\/8Q+wP\/Qyp\/18zb\/iI+Zf9C2ofvB\/aUP\/AD0T86P7Si\/56J+dfg\/\/AMO2v2oP+hQ8X\/8Ag5j\/APj9H\/Dtr9qD\/oUPF\/8A4OY\/\/j9H\/EPsD\/0Mqf8AXzD\/AIiPmX\/QtqH7v\/2hF\/z0T86Dfw\/89E\/Ovwg\/4dtftQf9Ch4v\/wDBzH\/8fo\/4dtftQf8AQoeL\/wDwcx\/\/AB+j\/iH2B\/6GVP8Ar5h\/xEfMv+hbUPpz\/g4r+H1u0nwx8XQKgm3Xmj3Ei8M6sI5ogfpsmwOxc+te4\/8ABBHxtL4l\/YPj0qXbt8L6\/f2EJHUpI63nP\/ArpwPYAdq\/Ou+\/4Ji\/tJ6xEqXngXxLdoh3Ks+pwyKp9QGmIB9xX6N\/8EUv2dvHP7NvwM8V6T450C58P3l9rxureGaWNzJGYIkLjYxGMoa9nialgcNwrTy6GJjVnTndW7Nv\/M8XhSrj8VxbPMamGlShUg077X0\/yPtMHIpaRPu0tfi5+7BRRRQAUUUUAM2GlEQAp1FACYo20tFACYoxS0UAJijFLRQAmKMUtFADSvFNEW1u9SUUB5iAYFLRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAFFFFABRRRQAUUUUAf\/\/Z",
         "EarlyEduUser":false,
         "School":"Example school"
      }
   ]
}
````

You may ask, what is the _Role_ thing you've put there?

### Roles 
***
Wilma has a functionality to have many "users" in one username
So you would have your i.e. teacher user and your child's user under the same username

Role user works this way:
1. You log in like any wilma user. Homepage is slightly different. You don't have groups, exams, etc. You have your formkey and roles.
2. When user selects their role, Wilma URL gets appended by the `Slug`, so if wilma's normal URL would be like this: `https://<your_wilma_server>/`, it will become `https://<your_wilma_server>/!025678`
3. With the new URL, you can make basic Wilma requests as usual.