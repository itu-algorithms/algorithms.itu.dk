require "rake"
require "yaml"
require "fileutils"

def create_content(filename, front_matter)
  abort "#{filename} already exists" if File.exist?(filename)
  FileUtils.mkdir_p(File.dirname(filename))
  File.write(filename, front_matter.to_yaml + "---\n\n")
  puts "Created #{filename}"
end

desc "Create a page: rake page name=about.md"
task :page do
  name = ENV.fetch("name", "new-page.md")
  name = File.join(name, "index.html") if File.extname(name).empty?
  title = File.basename(name, File.extname(name)).tr("_-", " ").split.map(&:capitalize).join(" ")
  create_content(name, { "layout" => "default", "title" => title })
end

desc "Start the local development server"
task :preview do
  sh "bundle", "exec", "jekyll", "serve"
end
