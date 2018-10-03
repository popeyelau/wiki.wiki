生成文字水印
```objc
    UIImage *image = [UIImage imageNamed:@"popeye"];
    //开启图片原始大小的上下文
    UIGraphicsBeginImageContextWithOptions(image.size, NO, 0.0);
    //把图片绘制到上下文中
    [image drawAtPoint:CGPointZero];
    //文字属性
    NSString *title = @"@Popeye";
    NSDictionary *attr = @{NSFontAttributeName: [UIFont systemFontOfSize:24], NSForegroundColorAttributeName : [UIColor whiteColor]};
    //根据文字属性，计算出文字大小
    CGSize titleSize = [title sizeWithAttributes:attr];
    CGFloat margin = 10.0;
    CGPoint titlePoint = CGPointMake(image.size.width - titleSize.width - margin , image.size.height - titleSize.height - margin);
    //将文字绘制到上下文中
    [title drawAtPoint: titlePoint withAttributes: attr];
    //从上下文中生成图片
    UIImage *newImage = UIGraphicsGetImageFromCurrentImageContext();
    //关闭上下文
    UIGraphicsEndImageContext();
```