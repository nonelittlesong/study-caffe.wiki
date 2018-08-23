**参考**  
* [用AlexNet训练自己的数据集](http://bealin.github.io/2016/10/23/Caffe%E5%AD%A6%E4%B9%A0%E7%B3%BB%E5%88%97%E2%80%94%E2%80%942%E7%94%A8AlexNet%E8%AE%AD%E7%BB%83%E8%87%AA%E5%B7%B1%E7%9A%84%E6%95%B0%E6%8D%AE%E9%9B%86/)

一、 生成标签
-----------
python代码:  
```py
import argparse
import sys, os
def writeouput(result, path):
    if os.path.isfile(path):
        f = open(path, 'a')
        f.write(result + '\n')
        f.close()
    else:
        f = open(path, 'w')
        f.write(result + '\n')
        f.close()
def main(argv)
    parser = argparse.ArgumentParser()
    parser.add_argument(
        "image_name",
        help = "Input image, directory or npy."
    )
    parser.add_argument(
        "image_label",
        help = "Output npy filename."
    )

    args = parser.parse_args()
    writeouput(args.image_name+" "+args.image_label, '/add/your/path/all.txt')
if __name__ == '__main__':
    main(sys.argv)
```
shell:

    image_path = '/add/your/images/path/*.jpg'
    image_label = '0'
    for image_name in $image_path; do python inputTxt.py $imagename $image_label; done

