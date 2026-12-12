# frozen_string_literal: true

require 'erb'
require 'net/http'

# URL where our MacOS builds are located
DOWNLOAD_BASE_URL = 'https://downloads.voxpupuli.org'
# URL where our MacOS builds are located
MACOS_BASE_URL = "#{DOWNLOAD_BASE_URL}/mac".freeze
# URL where the checksums of our MacOS builds are located
MACOS_CHECKSUMS_BASE_URL = "#{DOWNLOAD_BASE_URL}/checksums/mac".freeze
# MacOS architectures we can support (symbolized)
SUPPORTED_ARCHITECTURES = %i[arm64 x86_64].freeze
# Minimal supported MacOS version
MINIMAL_MACOS_VERSION_SUPPORTED = 'ventura'
# RE to decompose installer filename in a href
INSTALLER_HREF_RE = /href="([\w-]+)-(\d+\.\d+\.\d+(?:\.\d+)?)-\d\.macos\.all\.(#{SUPPORTED_ARCHITECTURES.join('|')})\.dmg"/
# Opposite to the above. Recompose installer filename from parts
def pinfo_to_filename(pinfo)
  "#{pinfo[:name]}-#{pinfo[:version]}-1.macos.all.#{pinfo[:arch]}.dmg"
end

def get_with_redirs(http, path, limit: 10)
  raise 'too many HTTP redirects' if limit.zero?

  response = http.get(path)
  return response unless response == Net::HTTPRedirection

  get_with_redirs(http, response['location'], limit: limit - 1) if response == Net::HTTPRedirection
end

# Crawl the collection and gather supported OSes/packages/versions/etc.
# Returns array of hashes [{ pkg: ..., version: ..., arch: ... }, {...}]
def gather_downloads(collection)
  uri = URI("#{MACOS_BASE_URL}/#{collection}")

  puts "+ Crawling #{uri}/ ..."
  Net::HTTP.start(uri.hostname) do |http|
    resp = get_with_redirs(http, "#{uri.path}/") # Keep the trailing slash
    resp.body.scan(INSTALLER_HREF_RE).map do |x|
      { name: x[0], version: x[1], arch: x[2] }
    end
  end
end

# Get the checksum of a package from the published .sha256 sidecar
def get_checksum(filename, collection)
  uri = URI("#{MACOS_CHECKSUMS_BASE_URL}/#{collection}/#{filename}.sha256")

  puts "+ Fetching checksum for #{filename} ..."
  Net::HTTP.start(uri.hostname) do |http|
    resp = get_with_redirs(http, uri.path)
    raise "no checksum file for #{filename}" unless resp.is_a? Net::HTTPSuccess

    hash, = resp.body.to_s.strip.split(/\s+/)
    raise "malformed checksum file for #{filename}" unless hash&.match?(/\A[0-9a-f]{64}\z/)

    hash
  end
end

namespace :brew do
  desc 'Render cask file for a specific package: rake brew:cask[openbolt,8] or rake brew:cask[agent,8]'
  task :cask, [:pkg, :collection] do |_task, args|
    pkg = args[:pkg]
    collection = "openvox#{args[:collection]}"
    cask = "#{collection}-#{pkg}"

    puts "Updating #{cask} cask ..."

    # Map pkg to a remote file name on the download server
    remote_name = {
      'agent' => 'openvox-agent',
    }.fetch(pkg, pkg)

    all_packages = gather_downloads(collection)
    my_packages = all_packages.filter { |x| x[:name] == remote_name }
    max_version_by_arch = my_packages.group_by { |x| x[:arch] }.transform_values do |pkgs|
      pkgs.max_by { |x| Gem::Version.new(x[:version]) }
    end

    package_data = max_version_by_arch.to_h do |arch, pinfo|
      filename = pinfo_to_filename(pinfo)
      [arch, pinfo.merge(
        sha256: get_checksum(filename, collection),
        filename: filename,
      ),]
    end

    source_stanza_erb = ERB.new(File.read(File.join(__dir__, 'templates', 'source_stanza.erb')), trim_mode: '-')
    source_stanza_content = source_stanza_erb.result_with_hash(
      base_url: "#{MACOS_BASE_URL}/#{collection}",
      remote_name: remote_name,
      minimal_macos_version_supported: MINIMAL_MACOS_VERSION_SUPPORTED,
      package_data: package_data,
    )

    cask_erb = ERB.new(File.read(File.join(__dir__, 'templates', "#{cask}.rb.erb")), trim_mode: '-')
    cask_content = cask_erb.result_with_hash(
      source_stanza: source_stanza_content,
    )

    File.write(File.join(__dir__, 'Casks', "#{cask}.rb"), cask_content)
  end

  namespace :cask do
    desc 'Render all supported casks'
    task :all do
      [
        ['agent', 8],
        ['agent', 9],
        ['openbolt', 8],
        ['openbolt', 9],
      ].each do |pkg, collection|
        Rake::Task['brew:cask'].invoke(pkg, collection)
        Rake::Task['brew:cask'].reenable # Allow the task to be re-invoked
      end
    end
  end
end
