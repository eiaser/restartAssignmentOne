1) What is the difference between null and undefined?
    undefined মানে কোনো ভ্যারিয়েবল ডিক্লেয়ার করা হয়েছে কিন্তু তাকে কোনো মান দেওয়া হয়নি।  
null মানে ইচ্ছাকৃতভাবে কোনো মান নেই বলে সেট করা হয়েছে।

2) What is the use of the map() function in JavaScript? How is it different from forEach()?
    map() অ্যারের প্রতিটি উপাদানের উপর কাজ করে এবং একটি নতুন অ্যারে রিটার্ন করে।  
forEach() শুধু লুপ চালায়, কিন্তু কোনো নতুন অ্যারে রিটার্ন করে না।

3) What is the difference between == and ===?
    == শুধু মান (value) তুলনা করে, প্রয়োজন হলে টাইপ পরিবর্তন করে।  
=== মান ও টাইপ (type) দুটোই একসাথে তুলনা করে, টাইপ পরিবর্তন করে না।

4) What is the significance of async/await in fetching API data?
    async/await অ্যাসিনক্রোনাস কোডকে সহজ ও পরিষ্কারভাবে লেখার সুযোগ দেয় এবং Promise হ্যান্ডল করা সহজ করে।  
এটি কোডকে সিঙ্ক্রোনাসের মতো পড়তে সাহায্য করে

5) Explain the concept of Scope in JavaScript (Global, Function, Block).
    Scope হলো ভ্যারিয়েবলের কার্যপরিধি বা কোথা থেকে তাকে ব্যবহার করা যাবে।  
Global scope পুরো প্রোগ্রামে কাজ করে, Function scope শুধু নির্দিষ্ট ফাংশনের ভিতরে কাজ করে, আর Block scope {} এর ভিতরে সীমাবদ্ধ থাকে।