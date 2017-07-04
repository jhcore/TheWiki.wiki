= JavaScript Useful Tips, Tricks and Best Practices

== JavaScript replaceAll method

String.prototype.replaceAll = function(search, replacement) {
    var target = this;
    return target.replace(new RegExp(search, 'g'), replacement);
};
